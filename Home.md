<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>Quiz de Emagrecimento</title>
  <style>
    body {
      font-family: 'Segoe UI', sans-serif;
      background: linear-gradient(to right, #f0f4f8, #dceefb);
      margin: 0;
      padding: 0;
    }
    .container {
      max-width: 600px;
      margin: 40px auto;
      background: #fff;
      border-radius: 14px;
      box-shadow: 0 8px 20px rgba(0,0,0,0.1);
      padding: 40px;
      transition: all 0.3s ease;
    }
    h2 {
      text-align: center;
      color: #2c3e50;
    }
    .step {
      display: none;
    }
    .step.active {
      display: block;
    }
    .options {
      margin-top: 20px;
    }
    .options button {
      display: block;
      width: 100%;
      padding: 14px;
      margin-bottom: 12px;
      font-size: 16px;
      border: none;
      border-radius: 10px;
      background-color: #3498db;
      color: white;
      cursor: pointer;
      transition: background 0.3s ease;
    }
    .options button:hover {
      background-color: #2980b9;
    }
    .final {
      text-align: center;
      animation: fadeIn 0.8s ease-in-out;
    }
    @keyframes fadeIn {
      from {opacity: 0;}
      to {opacity: 1;}
    }
    .animated-btn {
      margin-top: 30px;
      padding: 16px 30px;
      font-size: 18px;
      font-weight: bold;
      color: white;
      background: linear-gradient(45deg, #00c6ff, #0072ff);
      border: none;
      border-radius: 12px;
      text-decoration: none;
      cursor: pointer;
      box-shadow: 0 4px 15px rgba(0,0,0,0.2);
      transition: all 0.3s ease-in-out;
    }
    .animated-btn:hover {
      transform: scale(1.05);
      background: linear-gradient(45deg, #0072ff, #00c6ff);
    }
  </style>
</head>
<body>
  <div class="container">
    <h2>Descubra o Melhor Caminho Para Emagrecer</h2>
    <div id="quiz"></div>
  </div>

  <script>
    const quizData = [
      {
        question: "Qual é o seu principal objetivo com o emagrecimento?",
        options: ["Perder gordura abdominal", "Ganhar energia", "Melhorar autoestima", "Melhorar saúde geral"]
      },
      {
        question: "Com que frequência você pratica atividade física?",
        options: ["Todos os dias", "3 a 4 vezes por semana", "1 a 2 vezes por semana", "Quase nunca"]
      },
      {
        question: "Qual é o seu maior desafio atualmente?",
        options: ["Falta de tempo", "Ansiedade", "Fome constante", "Falta de motivação", "Dificuldade em manter o foco"]
      },
      {
        question: "Você já tentou alguma dieta?",
        options: ["Sim, várias", "Sim, mas não deu certo", "Não, nunca tentei", "Atualmente estou em uma"]
      },
      {
        question: "Como é sua alimentação no dia a dia?",
        options: ["Equilibrada", "Muitas besteiras", "Pulo refeições", "Como por ansiedade"]
      },
      {
        question: "Qual seu gênero?",
        options: ["Feminino", "Masculino", "Prefiro não informar"]
      },
      {
        question: "Qual sua faixa etária?",
        options: ["Menos de 18", "18-25", "26-35", "36-45", "46-60", "Mais de 60"]
      },
      {
        question: "Você estaria disposta(o) a seguir um método natural para emagrecer?",
        options: ["Sim", "Talvez", "Depende do método", "Prefiro algo com resultados rápidos"]
      }
    ];

    let currentStep = 0;

    function showStep() {
      const quizContainer = document.getElementById("quiz");
      quizContainer.innerHTML = "";

      if (currentStep < quizData.length) {
        const stepData = quizData[currentStep];
        const stepEl = document.createElement("div");
        stepEl.className = "step active";
        stepEl.innerHTML = \`
          <h3>\${stepData.question}</h3>
          <div class="options">
            \${stepData.options.map(option => \`<button onclick="handleOptionClick()">\${option}</button>\`).join("")}
          </div>
        \`;
        quizContainer.appendChild(stepEl);
      } else {
        quizContainer.innerHTML = \`
          <div class="final">
            <h3>Parabéns! Temos uma recomendação perfeita para você!</h3>
            <p>Descubra o método natural que tem ajudado milhares de pessoas a emagrecer com saúde, sem dietas malucas.</p>
            <a class="animated-btn" href="https://go.hotmart.com/C99236376F" target="_blank">Ver Oferta Agora</a>
          </div>
        \`;
      }
    }

    function handleOptionClick() {
      currentStep++;
      showStep();
    }

    window.onload = showStep;
  </script>
</body>
</html>
