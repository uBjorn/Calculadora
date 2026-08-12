<script setup lang="ts">
import { ref } from 'vue';
import Soma from './components/soma.vue';
import Sub from './components/sub.vue';
import Mult from './components/mult.vue';
import Div from './components/div.vue';


let showSoma = ref(false);
let showSub = ref(false);
let showMult = ref(false);
let showDiv = ref(false);


function soma() {
  showSoma.value = true;
  showSub.value = false;
  showMult.value = false;
  showDiv.value = false;
}

function subtracao() {
  showSoma.value = false;
  showSub.value = true;
  showMult.value = false;
  showDiv.value = false;
}

function multiplicacao() {
  showSoma.value = false;
  showSub.value = false;
  showMult.value = true;
  showDiv.value = false;
}

function divisao() {
  showSoma.value = false;
  showSub.value = false;
  showMult.value = false;
  showDiv.value = true;
}



</script>

<template>
  <main class="calculador">
  <h1>Calculadora</h1>
  <p>
    Execute as 4 operações básicas
  </p>

  <div class="operacao-container">
      <h2>Escolha a operação:</h2>
      <!-- Adicione esta div em volta dos botões -->
      <div class="botoes">
        <button @click="soma">+</button>
        <button @click="subtracao">-</button>
        <button @click="multiplicacao">*</button>
        <button @click="divisao">/</button>
      </div>
    </div>

  <Soma v-if="showSoma"/>
   
  <Sub v-if="showSub"/>

  <Mult v-if="showMult"/>

  <Div v-if="showDiv"/>
</main>

</template>

<style scoped>
.calculador {
  background: linear-gradient(135deg, #0c0ce2 0%, #191920 100%);
  color: #ffffff;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  min-height: 100vh;
  text-align: center;
  font-family: Arial, sans-serif;
}

h1 {
  color: #ffffff;
  font-size: 4em;
  font-family: 'Franklin Gothic Medium', 'Arial Narrow', Arial, sans-serif;
  margin-bottom: 0.2em;
}

p {
  color: #fbff18;
  font-family: 'Arial', sans-serif;
  font-weight: 600;
  font-size: 1.5em;
  margin-bottom: 1.5rem;
}

h2 {
  font-size: 1.2rem;
  color: #ffffff;
  font-family: 'Arial', sans-serif;  
  margin-bottom: 1rem;
}

/* Faz os botões ficarem lado a lado (row) */
.botoes {
  display: flex;
  flex-direction: row;
  justify-content: center;
  gap: 12px; /* Espaço entre cada botão */
  margin-bottom: 2rem;
}

/* Estilo bonitinho pros botões */
.botoes button {
  font-size: 1.5rem;
  font-weight: bold;
  width: 45px;
  height: 45px;
  border: 2px solid #333;
  border-radius: 8px;
  background-color: #f0f0f0;
  cursor: pointer;
  transition: all 0.2s ease;
}

.botoes button:hover {
  background-color: #0a07e9;
  color: #fff;
  border-color: #0a07e9;
  transform: translateY(-2px);
}
</style>