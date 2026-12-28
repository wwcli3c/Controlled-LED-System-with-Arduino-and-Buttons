<p align="center"><img src="assets/banner.svg" width="100%" alt="Arduino Buttons and LEDs. Three push buttons, three LEDs: each light is on for as long as its button is held."></p>

An Arduino project with three push buttons and three LEDs. Each light is on for as long as its button is held, which makes it a clear first example of digital input and output.

<p align="center">
  <a href="#demo"><img src="assets/nav/demo.svg" width="32%" alt="Demo: Press, light, release"></a>
  <a href="#wiring"><img src="assets/nav/wiring.svg" width="32%" alt="Wiring: Pins and parts"></a>
  <a href="#code"><img src="assets/nav/code.svg" width="32%" alt="Code: Three lines do the work"></a>
</p>

<p align="center"><img src="https://img.shields.io/badge/Arduino-00878F?logo=arduino&amp;logoColor=white&amp;style=for-the-badge" alt="Arduino"></p>

## Demo

<p align="center"><img src="assets/demo.gif" width="100%" alt="Buttons are pressed in different combinations and the matching LEDs light up"></p>

<sub>A simulation of the sketch's logic, drawn over the circuit diagram.</sub>

## Wiring

| Button pin | LED pin |
|---|---|
| D2 | D5 |
| D3 | D6 |
| D4 | D7 |

**Parts:** Arduino Uno, breadboard, 3 push buttons, 3 red LEDs, 3 resistors for the LEDs (220 to 330 Ω), 3 pull-down resistors for the buttons (10 kΩ) and jumper wires.

![Circuit with an Arduino Uno, three buttons and three LEDs on a breadboard](assets/circuit-diagram.png)

## Code

Each pass through `loop()` copies the state of every button to its LED:

```cpp
digitalWrite(ledPin1, digitalRead(buttonPin1));
digitalWrite(ledPin2, digitalRead(buttonPin2));
digitalWrite(ledPin3, digitalRead(buttonPin3));
```

The pull-down resistors keep each input at LOW until its button is pressed.

## Getting started

1. Build the circuit shown above.
2. Open `button_led_control/button_led_control.ino` in the Arduino IDE.
3. Upload it to an Arduino Uno and press the buttons.
