# EXPERIMENT NO. 5 – ZENER DIODE AS VOLTAGE REGULATOR

| **Name:** |Udhaya Giri V | **Reg. No.:** | 212225040475|
|---|---|---|---|
| **Date:** | | **Batch / Section:** | |

---

## AIM

To study the Zener diode as a voltage regulator and to obtain its line regulation and load regulation characteristics.

## APPARATUS REQUIRED

| S. No. | Name of the apparatus | Range | Quantity |
|:---:|:---:|:---:|:---:|
| 1 | Zener diode | 1N4735A | 1 |
| 2 | Resistors | 1 kΩ, 10 kΩ | 1 each |
| 3 | Regulated power supply | (0–30) V DC | 1 |
| 4 | Breadboard | — | 1 |
| 5 | Digital ammeter | (0–200) mA | 1 |
| 6 | Digital voltmeter | (0–20) V DC | 1 |
| 7 | Decade resistance box (load RL) | — | 1 |
| 8 | Connecting wires | — | As required |
| 9 | Simulation software | Proteus Design Suite | 1 |

## THEORY

A Zener diode is a heavily doped p-n junction diode, specially made to operate in the breakdown region. When reverse biased beyond a particular voltage, called the Zener breakdown voltage (Vz), it starts conducting heavily. Once it conducts, it maintains an almost constant voltage across its terminals whatever the current through it, i.e. it has a very low dynamic resistance. A series resistor Rs is connected to limit the current, since a high current can permanently damage the device.

In a Zener voltage regulator, the Zener diode is connected in reverse bias in parallel with the load, and the series resistor Rs is connected between the supply and the load. Any change in input voltage or load current changes the Zener current, while the output voltage across the load stays nearly constant at Vz.

**Line regulation:** the ability of the regulator to keep the output voltage constant when the input voltage varies, with the load kept constant.

**Load regulation:** the ability of the regulator to keep the output voltage constant when the load resistance (load current) varies, with the input voltage kept constant.

## PRECAUTIONS

1. While doing the experiment, do not exceed the ratings of the Zener diode; this may damage the diode.
2. Connect the voltmeter and ammeter in correct polarities as shown in the circuit diagram.
3. Do not switch ON the power supply unless the circuit connections have been checked as per the circuit diagram.

## PROCEDURE

### A. Line regulation

1. Connections are made as per the line regulation circuit diagram, with a fixed load resistance RL.
2. Vary the regulated power supply (input) voltage Vin in steps.
3. For each input voltage, note the output voltage Vo across the load and tabulate the readings.
4. Plot a graph of input voltage Vin (x-axis) versus output voltage Vo (y-axis).

### B. Load regulation

1. Connections are made as per the load regulation circuit diagram.
2. Set the input voltage Vin to a constant value above the Zener voltage.
3. Note the no-load output voltage VNL with the load disconnected.
4. Connect the load and vary the load resistance RL in steps; note the output voltage Vo for each value and tabulate the readings.
5. Plot a graph of load resistance RL (x-axis) versus output voltage Vo (y-axis).

## CIRCUIT DIAGRAM

### A. Line regulation

<img width="1280" height="588" alt="WhatsApp Image 2026-12-07 at 10 38 10 PM" src="https://github.com/user-attachments/assets/ed97c00b-4689-42e3-b2ae-42de97fbae5e" />

**Figure 1:** Zener voltage regulator – line regulation

### B. Load regulation

<img width="1280" height="533" alt="WhatsApp Image 2026-12-07 at 10 38 11 PM (1)" src="https://github.com/user-attachments/assets/3a43fa54-1974-4ff3-b4b4-f8c8bda957a6" />

**Figure 2:** Zener voltage regulator – load regulation

## SIMULATION USING PROTEUS

Build the Zener regulator circuit in Proteus using the 1N4735A, the series resistor and the load. Vary the input voltage (line regulation) and the load resistance (load regulation), and paste screenshots showing the meter readings.

### A. Line regulation – simulation

<img width="1014" height="486" alt="Screenshot 2026-12-08 133046" src="https://github.com/user-attachments/assets/0e14c3c4-1adb-4fa9-9dc2-d8b45601ca54" />

**Figure 3:** Proteus simulation – line regulation

### B. Load regulation – simulation

<img width="866" height="417" alt="Screenshot 2026-12-08 133057" src="https://github.com/user-attachments/assets/3f08475c-f9eb-4081-94b7-724d4315e3a2" />

**Figure 4:** Proteus simulation – load regulation

## TABULATION

### A. Line regulation (RL = ________ Ω, constant)

<img width="1280" height="668" alt="WhatsApp Image 2026-12-07 at 10 38 10 PM (1)" src="https://github.com/user-attachments/assets/0ea821bf-e5c9-404b-8dd2-576a3f0f9a37" />


### B. Load regulation (Vin = ________ V, constant; VNL = ________ V)

<img width="1280" height="591" alt="WhatsApp Image 2026-12-07 at 10 38 12 PM" src="https://github.com/user-attachments/assets/7e3a7b29-253b-4a86-8da7-c2da6b92bdae" />


## FORMULAE

- **% Line regulation = (ΔVo / ΔVin) × 100**
- **% Load regulation = (VNL − VFL) / VFL × 100**
- **Series resistance Rs = (Vin − Vz) / (Iz + IL)**

ΔVo – change in output voltage; ΔVin – change in input voltage; VNL – no-load output voltage; VFL – full-load output voltage; Vz – Zener voltage; Iz – Zener current; IL – load current.

## MODEL GRAPH

### A. Line regulation (Vin vs Vo)

<img width="1280" height="684" alt="WhatsApp Image 2026-12-07 at 10 38 11 PM" src="https://github.com/user-attachments/assets/ea5131b4-a4d0-4102-8c03-8b288d3648cc" />

**Figure 5:** Line regulation characteristics

### B. Load regulation (RL vs Vo)

<img width="1280" height="721" alt="WhatsApp Image 2026-12-07 at 10 38 12 PM (1)" src="https://github.com/user-attachments/assets/4504f927-6d27-4611-9e2f-c77004121e66" />

**Figure 6:** Load regulation characteristics

## RESULT

Thus, the Zener diode was used as a voltage regulator, and its line regulation and load regulation characteristics were obtained.
