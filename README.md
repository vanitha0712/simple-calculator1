# Ex04 Simple Calculator - React Project
## Date:5-12-2026
## Name : B.Vanitha
## Reg No :212225220117

## AIM
To  develop a Simple Calculator using React.js with clean and responsive design, ensuring a smooth user experience across different screen sizes.

## ALGORITHM
### STEP 1
Create a React App.

### STEP 2
Open a terminal and run:
  <ul><li>npx create-react-app simple-calculator</li>
  <li>cd simple-calculator</li>
  <li>npm start</li></ul>

### STEP 3
Inside the src/ folder, create a new file Calculator.js and define the basic structure.

### STEP 4
Plan the UI: Display screen, number buttons (0-9), operators (+, -, *, /), clear (C), and equal (=).

### STEP 5
Create a new file Calculator.css in src/ and add the styling.

### STEP 6
Open src/App.js and modify it.

### STEP 7
Start the development server.
  npm start

### STEP 8
Open http://localhost:3000/ in the browser.

### STEP 9
Test the calculator by entering numbers and operations.

### STEP 10
Fix styling issues and refine content placement.

### STEP 11
Deploy the website.

### STEP 12
Upload to GitHub Pages for free hosting.

## PROGRAM
```

import React, { useState } from "react";
import "./Calculator.css";

function Calculator() {
  const [display, setDisplay] = useState("");

  const handleClick = (value) => {
    setDisplay(display + value);
  };

  const clearDisplay = () => {
    setDisplay("");
  };

  const calculate = () => {
    try {
      if (!/^[0-9+\-*/.() ]+$/.test(display)) {
        setDisplay("Error");
        return;
      }

      const result = Function('"use strict"; return (' + display + ')')();

      if (!Number.isFinite(result)) {
        setDisplay("Error");
      } else {
        setDisplay(String(result));
      }
    } catch {
      setDisplay("Error");
    }
  };

  return (
    <div className="calculator">
      <h1>Simple Calculator</h1>

      <input
        type="text"
        className="display"
        value={display}
        readOnly
      />

      <div className="buttons">
        <button onClick={clearDisplay} className="clear">C</button>
        <button onClick={() => handleClick("/")}>/</button>
        <button onClick={() => handleClick("*")}>*</button>
        <button onClick={() => handleClick("-")}>-</button>

        <button onClick={() => handleClick("7")}>7</button>
        <button onClick={() => handleClick("8")}>8</button>
        <button onClick={() => handleClick("9")}>9</button>
        <button onClick={() => handleClick("+")}>+</button>

        <button onClick={() => handleClick("4")}>4</button>
        <button onClick={() => handleClick("5")}>5</button>
        <button onClick={() => handleClick("6")}>6</button>
        <button onClick={() => handleClick(".")}>.</button>

        <button onClick={() => handleClick("1")}>1</button>
        <button onClick={() => handleClick("2")}>2</button>
        <button onClick={() => handleClick("3")}>3</button>
        <button onClick={calculate} className="equal">=</button>

        <button onClick={() => handleClick("0")} className="zero">0</button>
      </div>
    </div>
  );
}

export default Calculator;

```
```

body {
  margin: 0;
  font-family: Arial, sans-serif;
  background: #e8eef5;
}

.calculator {
  width: 320px;
  margin: 60px auto;
  padding: 20px;
  background: white;
  border-radius: 15px;
  box-shadow: 0 5px 15px rgba(0,0,0,0.2);
}

h1 {
  text-align: center;
  font-size: 24px;
  color: #263238;
}

.display {
  width: 100%;
  height: 55px;
  box-sizing: border-box;
  margin-bottom: 15px;
  font-size: 25px;
  text-align: right;
  padding: 10px;
  border: 2px solid #ccc;
  border-radius: 8px;
}

.buttons {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 10px;
}

button {
  height: 55px;
  font-size: 20px;
  border: none;
  border-radius: 8px;
  background: #dce4ed;
  cursor: pointer;
}

button:hover {
  background: #b8c9dc;
}

.clear {
  background: #f44336;
  color: white;
}

.equal {
  background: #2196f3;
  color: white;
  grid-row: span 2;
  height: 120px;
}

.zero {
  grid-column: span 3;
}

@media (max-width: 400px) {
  .calculator {
    width: 85%;
    box-sizing: border-box;
  }
}

```
```

import React from "react";
import Calculator from "./Calculator";

function App() {
  return (
    <div>
      <Calculator />
    </div>
  );
}

export default App;


```


## OUTPUT
<img width="1048" height="795" alt="Screenshot 2026-12-05 232406" src="https://github.com/user-attachments/assets/c67464e8-5ca8-46b3-bb7e-a7c024e9b2da" />


## RESULT
The program for developing a simple calculator in React.js is executed successfully.
