

# 🚗 AI-Based Self-Driving Car Simulator

A fully functional self-driving car simulation built entirely in **vanilla JavaScript** — no external libraries or frameworks. This project demonstrates an AI-controlled vehicle navigating through dynamic traffic using a custom-built neural network and real-time sensor data.

---

## 🎯 Features

* 🧠 **Neural Network** for decision making (built from scratch)
* 📡 **Sensor Simulation** to detect road boundaries and nearby traffic
* 🛣️ **Multiple Lane Traffic** with dynamic cars and collision detection
* 🧠 **Brain Visualization** – watch the neural network learn and evolve
* 💾 **Persistent Learning** – save & load the best-performing "brain"
* 🧮 **Physics-Based Movement** – realistic car dynamics
* 🧪 **Evolutionary Learning** – train many cars and let the best survive

---

---

## 🔧 Technologies Used

| Tech                 | Purpose                                         |
| -------------------- | ----------------------------------------------- |
| **HTML & CSS**       | UI and layout                                   |
| **JavaScript (OOP)** | Core logic, AI, rendering                       |
| **Canvas API**       | 2D graphics rendering                           |
| **No Libraries**     | Neural network and all logic built from scratch |

---

## 📁 Project Structure

```
/project-root
  ├── index.html
  ├── style.css
  ├── main.js             # Game loop and rendering
  ├── car.js              # Car object & physics
  ├── neuralNetwork.js    # Neural network implementation
  ├── sensor.js           # Simulates LIDAR-like sensors
  ├── controls.js         # Keyboard & AI control
  ├── traffic.js          # Dynamic obstacle generation
  └── utils.js            # Helper functions
```

---

## 💡 How It Works

1. Each car is equipped with sensors to detect the environment.
2. A **Neural Network** receives sensor inputs and outputs control decisions (forward, left, right).
3. Multiple AI cars are trained using evolutionary strategies — the top performer is saved.
4. Over time, the car learns to avoid collisions and follow the road more effectively.

---

## 🧠 AI Brain Visualization

The simulation includes a **live view of the neural network**, showing how neurons fire and affect decision-making in real-time.

---

## 💾 Saving Progress

* The top-performing car's "brain" can be saved to `localStorage`
* Reload the simulation with this saved brain to continue training or compare

---

---

## 🚀 Get Started

```bash
# 1. Clone the repository
git clone https://github.com/your-username/self-driving-car-sim.git
cd self-driving-car-sim

# 2. Open index.html in a browser
```

> No dependencies needed! Just open the file in your browser.

---

## 🙌 Contributions

Have ideas for features or improvements? Feel free to fork the repo, create a PR, or open an issue. Let's build smarter cars together.

---


Let me know if you want this turned into an actual GitHub repo or if you'd like help generating screenshots or deploying a live demo!
