# Zdenduino

A compact custom ESP32-C3 development board designed in KiCad and manufactured through JLCPCB.

![Zdenduino PCB](docs/images/zdenduino_render.png)

## About The Project

Zdenduino started as a learning project focused on:

- Custom PCB design
- ESP32-C3 bring-up
- USB routing and impedance considerations
- Practical embedded hardware development
- PCBA manufacturing with JLCPCB

The goal was simple:

> Create a small, clean and fully functional ESP32 development board from scratch.

The result is a compact **31x42 mm** 2-layer PCB based on the **ESP32-C3-WROOM** module.

---

## Features

- ESP32-C3-WROOM module
- USB-C connectivity
- USB Serial/JTAG support
- Compact 2-layer PCB design
- Fully assembled through JLCPCB PCBA service
- GPIO breakout headers
- Designed in KiCad

---

## Hardware Overview

### MCU

- ESP32-C3-WROOM
- Single-core RISC-V @ 160 MHz
- Wi-Fi + Bluetooth LE
- Native USB support

### PCB

- 2-layer design
- All components on one side
- Compact form factor
- Optimized for low-cost manufacturing

---

## Repository Structure

```text
.
├── hardware/
│   ├── zdenduino-normal.kicad_pro        # Standard standalone PCB
│   ├── zdenduino-normal.kicad_pcb
│   ├── zdenduino-panel-done.kicad_pro    # 3x2 panelized version
│   ├── zdenduino-vcut.kicad_pro          # V-cut production preparation
│   └── production/
├── docs/
│   └── images/
├── firmware/
└── README.md
```text
.
├── hardware/
│   ├── zdenduino-normal.kicad_pro
│   ├── zdenduino-normal.kicad_pcb
│   └── production/
├── docs/
│   └── images/
├── firmware/
└── README.md
```

---

## Manufacturing

The boards were manufactured and assembled by JLCPCB.

This project uses:

- SMT assembly (PCBA)
- USB differential pair routing
- ESD protection
- Standard 2-layer stackup

---

## Complete BOM

| Designators | Footprint | Qty | Value / Part |
|---|---|---|---|
| C1, C2, C3, C4, C5 | 0805 | 5 | 4u7 Capacitors |
| C6, C9, C10 | 0805 | 3 | 100n Capacitors |
| C7, C8 | 0805 | 2 | 12p Capacitors |
| D1 | D_SOD-882D | 1 | LESD8D5.0T5G |
| J1 | USB_C_Receptacle_G-Switch_GT-USB-7010ASV | 1 | USB-C Connector |
| J2, J3 | PinHeader_1x08_P2.54mm_Vertical | 2 | GPIO Headers |
| R1, R2 | 0805 | 2 | 5k1 Resistors |
| R3, R4 | 0805 | 2 | 0R Resistors |
| R5, R7, R8, R9 | 0805 | 4 | 10k Resistors |
| R6 | 0805 | 1 | 100R Resistor |
| SW1, SW2 | SW_SPST_B3U-1000P | 2 | Push Buttons |
| U1 | SOT-23-6_Handsoldering | 1 | USBLC6-2SC6 |
| U2 | SOT-23-5_HandSoldering | 1 | AP2112K-3.3 |
| U3 | ESP32-C3-WROOM-02 | 1 | ESP32-C3-WROOM-02 |
| Y1 | Crystal_SMD_3215-2Pin_3.2x1.5mm | 1 | 40 MHz Crystal |

---|---|
| ESP32-C3-WROOM | Main microcontroller module |
| USB-C Connector | Power and programming |
| Crystal Oscillator | 40 MHz system clock |
| ESD Protection Diode | USB protection |
| GPIO Headers | External IO access |

---

## First Bring-Up

After assembly:

1. Connect the board through USB-C
2. Hold the **BOOT** button while connecting if needed
3. Select **ESP32C3 Dev Module** in Arduino IDE
4. Upload firmware normally
5. Press the **RESET / BOOT** button after flashing to start the uploaded program

Example blink test:

```cpp
const int pins[] = {4, 5, 6, 7};

void setup() {
  for (int i = 0; i < 4; i++) {
    pinMode(pins[i], OUTPUT);
  }
}

void loop() {
  for (int i = 0; i < 4; i++) {
    digitalWrite(pins[i], HIGH);
  }

  delay(500);

  for (int i = 0; i < 4; i++) {
    digitalWrite(pins[i], LOW);
  }

  delay(500);
}
```

---

## Planned Improvements

Future revisions may include:

- Power LED
- Better GPIO connector layout
- Castellated edges
- Additional shields and expansion boards
- Industrial IoT sensor board
- More analog-focused design

Possible future platforms:

- ESP32-C6
- STM32U5

---

## Blog Posts

Project development logs:

- Part 1 — PCB Design & Manufacturing
- Part 2 — Arrival & Testing

---

## Tools Used

- KiCad
- Arduino IDE
- JLCPCB
- Fabrication Toolkit Plugin

---

## License

This project is open-source.

Feel free to use it for learning, inspiration, or as a starting point for your own ESP32 hardware projects.

---

## Author

Created by Zdenek / Zdenda.

