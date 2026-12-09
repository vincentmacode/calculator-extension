# Calculator Extension

A small calculator that opens as a popup from the Chrome toolbar. It works with both mouse and keyboard, and it evaluates expressions with its own parser instead of `eval()`.

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
![Chrome Extension](https://img.shields.io/badge/Chrome-Manifest%20V3-4285F4?logo=googlechrome&logoColor=white)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)
![Permissions: none](https://img.shields.io/badge/permissions-none-brightgreen)
[![Live demo](https://img.shields.io/badge/demo-live-00C7B7?logo=netlify&logoColor=white)](https://curious-queijadas-calculator.netlify.app/)

[Live demo](https://curious-queijadas-calculator.netlify.app/) · [Features](#features) · [Installation](#installation) · [How it works](#how-it-works) · [Contributing](#contributing) · [License](#license)

**▶ [Try the calculator live at curious-queijadas-calculator.netlify.app](https://curious-queijadas-calculator.netlify.app/)**. This is the same calculator as a web page, so you can try it before installing the extension.

[![The calculator popup with a peach display and a grid of blue and red buttons](docs/screenshot.png)](https://curious-queijadas-calculator.netlify.app/)

---

## Table of contents

- [Features](#features)
- [Keyboard shortcuts](#keyboard-shortcuts)
- [Installation](#installation)
- [Usage](#usage)
- [Project structure](#project-structure)
- [How it works](#how-it-works)
- [Privacy](#privacy)
- [Roadmap](#roadmap)
- [Contributing](#contributing)
- [License](#license)

## Features

- **Toolbar popup:** one click on the extension icon opens the calculator.
- **Four operations:** addition, subtraction, multiplication and division, with correct operator precedence (`2+3*4` gives `14`).
- **Parentheses:** group expressions from the keyboard, for example `(2+3)*4`.
- **Decimals and `00`:** a decimal-point button and a double-zero button for entering large numbers quickly.
- **Full keyboard support:** the display is focused when the popup opens, so you can start typing straight away.
- **No `eval()`:** expressions are checked against a character allow-list and evaluated by a small parser written for this project.
- **Clear error handling:** invalid input shows `Malformed Operation` instead of failing silently.
- **No permissions:** the extension asks for no browser permissions and makes no network requests.

## Keyboard shortcuts

| Key                         | Action                         |
| --------------------------- | ------------------------------ |
| `0`–`9`, `.`                | Enter a number                 |
| `+` `-` `*` `/`             | Enter an operator              |
| `(` `)`                     | Enter a parenthesis            |
| `Enter`                     | Evaluate (same as `=`)         |
| `Backspace`                 | Delete the last character (`DEL`) |
| `Escape`                    | Clear everything (`C`)         |

## Installation

The extension isn't published on the Chrome Web Store, so you load it from source.

### Prerequisites

- Google Chrome, or another Chromium-based browser that supports Manifest V3 extensions (Edge, Brave, Opera).

### Load the extension

1. Clone the repository:

   ```bash
   git clone https://github.com/vincentmacode/calculator-extension.git
   ```

2. Open `chrome://extensions` (in Edge, `edge://extensions`).
3. Turn on **Developer mode** (top-right toggle).
4. Click **Load unpacked** and select the `calculator-extension` folder.
5. Pin the extension from the puzzle-piece menu so its icon stays in the toolbar.

To pick up code changes, click the reload icon on the extension's card in `chrome://extensions`.

### Run it without installing

`index.html` is a normal web page, so you can try the calculator in the [live demo](https://curious-queijadas-calculator.netlify.app/), or open `index.html` directly in any browser.

## Usage

1. Click the calculator icon in the toolbar.
2. Enter an expression with the buttons or the keyboard.
3. Press `=` or `Enter` to see the result.
4. Use `DEL` to remove the last character, or `C` to start again.

## Project structure

```text
calculator-extension/
├── manifest.json     # Manifest V3: name, version, icons, popup
├── index.html        # Popup markup: the display and the button grid
├── styles.css        # Grid layout and button colours
├── script.js         # Button and keyboard handling, plus the expression evaluator
├── icons/            # Toolbar and store icons (16, 48, 128 px) as PNG and SVG
├── tools/
│   └── convert.ps1   # Empty placeholder
├── docs/
│   └── screenshot.png
├── LICENSE
└── README.md
```

## How it works

**Input.** Each button adds its label to a read-only `<textarea>`. Three buttons are special: `C` clears it, `DEL` removes the last character, and `=` evaluates it. A `keydown` listener maps keys to the same actions.

**Evaluation.** `calculate()` in `script.js` runs in three steps:

1. **Validate:** the input is rejected unless it contains only digits, `+ - * / ( ) .` and spaces.
2. **Parse:** the expression is split into tokens and converted to Reverse Polish Notation with the [shunting-yard algorithm](https://en.wikipedia.org/wiki/Shunting_yard_algorithm). This handles operator precedence and parentheses.
3. **Evaluate:** the RPN tokens are computed with a stack.

Any error along the way, such as mismatched parentheses or a missing number, returns `Malformed Operation`.

## Privacy

The extension requests no permissions, collects no data and makes no network requests. Everything runs locally in the popup.

## Roadmap

These are known limitations and ideas for improvement:

- [ ] Support negative numbers (unary minus). `-5+3` currently shows `Malformed Operation`.
- [ ] Show a friendly message for division by zero instead of `Infinity`.
- [ ] Round floating-point results, so `0.1+0.2` shows `0.3` instead of `0.30000000000000004`.
- [ ] Give the blank button in the top row a job, such as `(`, `)` or `%`.
- [ ] Accept the `=` key as well as `Enter`.
- [ ] Add a short history of recent calculations.
- [ ] Publish to the Chrome Web Store.

## Contributing

Contributions are welcome.

1. Fork the repository.
2. Create a branch: `git checkout -b feature/your-feature`.
3. Commit your changes with a clear message.
4. Push the branch and open a pull request that describes what changed and why.

Please keep the extension permission-free and dependency-free. Load it unpacked and test it before opening a pull request.

## License

This project is licensed under the [MIT License](LICENSE).
