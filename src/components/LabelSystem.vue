<template>
  <div class="label-selector">
    <h3>Apply Labels</h3>
    <div v-for="(label, index) in labels" :key="index" class="label-tag">
      {{ label }}
    </div>
    <div v-if="newLabel">
      <input v-model="newLabel" placeholder="New label" />
      <button @click="addLabel">Add</button>
    </div>
  </div>
</template>

<script>
export default {
  data() {
    return {
      labels: [],
      newLabel: ''
    }
  },
  methods: {
    addLabel() {
      if (this.newLabel.trim()) {
        this.labels.push(this.newLabel.trim());
        this.newLabel = '';
      }
    }
  }
}
</script>

<style>
.label-selector {
  margin: 20px;
  padding: 15px;
  border: 1px solid #ccc;
  border-radius: 5px;
}
.label-tag {
  display: inline-block;
  margin: 5px;
  padding: 5px 10px;
  background-color: #f0f0f0;
  border: 1px solid #ccc;
  border-radius: 3px;
}
</style>