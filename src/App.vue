<script setup>
import { ref, watch, computed } from 'vue'

const newTaskText = ref('')
const editingTaskId = ref(null)
const editingText = ref('')
const savedTasks = localStorage.getItem('tasks')
const tasks = ref(savedTasks ? JSON.parse(savedTasks) : [])
let nextId = tasks.value.length > 0 ? Math.max(...tasks.value.map((task) => task.id)) + 1 : 1

watch(
  tasks,
  (newTasks) => {
    localStorage.setItem('tasks', JSON.stringify(newTasks))
  },
  { deep: true },
)

const filter = ref('all')

function addTask() {
  if (newTaskText.value.trim() === '') return

  tasks.value.push({
    id: nextId++,
    text: newTaskText.value.trim(),
    completed: false,
  })

  newTaskText.value = ''
}

function deleteTask(id) {
  tasks.value = tasks.value.filter((task) => task.id !== id)
}

function startEditing(task) {
  editingTaskId.value = task.id
  editingText.value = task.text
}

function toggleTaskCompletion(id) {
  const task = tasks.value.find((task) => task.id === id)
  if (task) {
    task.completed = !task.completed
  }
}

function clearCompleted() {
  tasks.value = tasks.value.filter((task) => !task.completed)
}

const filteredTasks = computed(() => {
  if (filter.value === 'completed') {
    return tasks.value.filter((task) => task.completed)
  } else if (filter.value === 'incomplete') {
    return tasks.value.filter((task) => !task.completed)
  } else {
    return tasks.value
  }
})

const totalCount = computed(() => {
  return tasks.value.length
})

const remainingCount = computed(() => {
  return tasks.value.filter((task) => !task.completed).length
})

const completedCount = computed(() => {
  return tasks.value.filter((task) => task.completed).length
})

const isEmpty = computed(() => {
  return filteredTasks.value.length === 0
})
</script>

<template>
  <div class="flex flex-col items-center text-3xl gap-5">
    <h1 class="text-5xl font-bold text-green-500">My Vuetodo list</h1>
    <div>
      <h2 class="text-4xl font-semibold px-2 py-1 text-center">What do you want to do?</h2>
      <div>
        <form @submit.prevent="addTask" class="flex flex-col gap-2">
          <input type="text" v-model="newTaskText" placeholder="Enter a new task"
            class="border border-gray-300 px-2 py-1" />
          <button class="border border-gray-300 px-2 py-1" type="submit">Add a new task</button>
        </form>
      </div>
      <div>
        <button class="border border-gray-300 px-2 py-1" @click="filter = 'all'">All</button>
        <button class="border border-gray-300 px-2 py-1" @click="filter = 'completed'">
          Completed
        </button>
        <button class="border border-gray-300 px-2 py-1" @click="filter = 'incomplete'">
          Incomplete
        </button>
        <button v-if="completedCount > 0" class="border border-gray-300 px-2 py-1" @click="clearCompleted">
          Clear completed
        </button>
      </div>
      <div class="flex justify-between mt-4">
        <p class="text-lg font-semibold text-red-700">{{ totalCount }} total tasks</p>
        <p class="text-lg font-semibold text-green-700">{{ completedCount }} completed tasks</p>
        <p class="text-lg font-semibold text-indigo-500">{{ remainingCount }} tasks remaining</p>
      </div>
      <p v-if="isEmpty" class="text-4xl text-center font-semibold text-yellow-500">
        No tasks to display
      </p>
      <ul>
        <li v-for="task in filteredTasks" :key="task.id" class="border border-gray-800 px-2 py-1">
          <template v-if="task.id === editingTaskId">
            <input v-model="editingText" type="text" class="border border-gray-300 px-2 py-1">
          </template>
          <template v-else>
            <span :class="{ 'line-through text-gray-800': task.completed }">
              {{ task.text }}
            </span>
            <button
              class="text-md ml-2 text-gray-500 hover:text-gray-400 focus-outline-1 focus-outline-offset-1 active:text-gray-500"
              @click="startEditing(task)">
              Edit
            </button>
            <button
              class="text-md ml-2 text-green-500 hover:text-green-400 focus-outline-1 focus-outline-offset-1 active:text-green-500"
              @click="toggleTaskCompletion(task.id)">
              Toggle
            </button>
            <button class="text-md ml-2 text-red-500 hover:text-red-300" @click="deleteTask(task.id)">
              X
            </button>
          </template>
        </li>
      </ul>
    </div>
  </div>
</template>
