# BrewPi-ESP "All-in-One" PCB (ESP32)

This is the "all-in-one" controller board for [BrewPi-ESP](https://github.com/thorrak/brewpi-esp8266). It combines the
main controller PCB, a 2-channel relay board, and a 5V 2A AC-to-DC power supply into a single PCB, so that one board
serves as a nearly-complete BrewPi-ESP build. It is designed for the LOLIN D32 Pro ESP32 microcontroller.

The current version is **v0.5**, designed in KiCad. Earlier (Eagle) versions of this board are available in my
[hardware repo](https://github.com/thorrak/thorrak_hardware/tree/master/ESP32%20BrewPi%20Boards).

| Top View | Bottom View |
|----------|-------------|
| ![Board Top](imgs/brewpi-aio-top.png) | ![Board Bottom](imgs/brewpi-aio-bottom.png) |


## Before You Start

> **WARNING - This board switches mains voltage.** Mains voltage can injure or kill. The board must be installed in an
> enclosure, and must be disconnected from mains power before you open that enclosure or touch the board.

> **WARNING - The relays on this version are active-high.** A relay turns ON when its GPIO pin is HIGH. The older
> Eagle boards (v0.1 and v0.2) are the opposite: their relays turn on when the pin is LOW. If you are replacing one of
> those boards, change the heat and cool pins' "inverted" setting to match. With the wrong setting, your heater or
> cooler will run when it is supposed to be off. Test with nothing plugged in, using the HEAT and COOL LEDs, before
> connecting a load.


## Features

- Integrated Mean Well IRM-10-5 power supply (5V 2A)
- Two relays (heat and cool), each with a status LED
- Separate fuses for the switched loads (8A, shared between heat and cool) and the power supply (2A)
- RJ-45 jack for connecting a separate [sensor board](https://github.com/thorrak/thorrak_hardware/tree/master/BrewPi%20Sensor%20Boards)
- Selectable 3.3V or 5V supply for the temperature sensors
- Supports the LOLIN TFT (through the D32 Pro's own connector) or a third-party ILI9341 TFT (through the box header)

### Is this the right board for you?

Compared with a build that uses a separate relay board and power supply, this board is easier to assemble, more compact,
and needs much less wiring. The tradeoffs are that a failed relay or power supply means repairing or replacing the whole
board, and that it is not suitable for higher-amperage loads. If you would rather use separate modules, see the
["One Size Fits Most" board](https://github.com/thorrak/thorrak_hardware/blob/master/ESP32%20BrewPi%20Boards/D32%20Pro%20-%20TFT%20OneSize.md).


## Ordering

Partially-assembled boards, including components, are available from my
[Tindie store](https://www.tindie.com/products/36856/).

To have boards made yourself, open the project in KiCad and export fabrication files for the vendor of your choice. It is
a 2-layer board measuring 78.7 x 93.6 mm (3.10 x 3.69 in).


## Design Files

- [KiCad Project](brewpi-aio.kicad_pro)
- [Schematic](brewpi-aio.kicad_sch)
- [Board](brewpi-aio.kicad_pcb)

The project was last saved in KiCad 10, and may not open in older versions.


## Bill of Materials

The LCSC part numbers are the ones assigned in the schematic, and can be used for assembly by JLCPCB.

| Reference      | Qty | Part                                      | LCSC      |
|----------------|-----|-------------------------------------------|-----------|
| PS1            | 1   | Mean Well IRM-10-5 power supply (5V 2A)   | C2857903  |
| RELAY1, RELAY2 | 2   | Songle SRD-05VDC-SL-C relay               | C35449    |
| F1             | 1   | 8A slow-blow fuse, 300V                   | C312480   |
| F2             | 1   | 2A slow-blow fuse, 300V                   | C312029   |
| RV1            | 1   | S14K275 varistor (TDK B72214S2271K101)    | C210689   |
| Q1, Q2         | 2   | AO3400A N-channel MOSFET, SOT-23          | C20917    |
| D1             | 1   | SMAJ7.0A TVS diode, SMA                   | C309904   |
| D3, D5         | 2   | M7 diode, SMA                             | C95872    |
| D2, D4, D6     | 3   | Red LED, 0603                             | C2286     |
| C1, C3         | 2   | 1uF capacitor, 0603                       | C15849    |
| C2, C4         | 2   | 0.1uF (100nF) capacitor, 0603             | C14663    |
| C5             | 1   | 1uF capacitor, 0805                       | C28323    |
| C6, C8, C10    | 3   | 0.1uF (100nF) capacitor, 0805             | C49678    |
| C9, C11        | 2   | 22uF capacitor, 1206                      | C12891    |
| C7             | 1   | 220uF 16V polymer capacitor, 6.3 x 12 mm  | C698141   |
| R1, R6, R9     | 3   | 560R resistor, 0603                       | C23204    |
| R4, R7         | 2   | 220R resistor, 0805                       | C17557    |
| R3, R5, R8     | 3   | 4.7k resistor, 0805                       | C17673    |
| J1, J2, J3     | 3   | 2-terminal screw terminal, 5mm pitch      | C8269     |
| X4             | 1   | RJ45 jack, unshielded                     | C3000197  |
| OW_VSEL0       | 1   | 3-pin male header, 2.54mm                 | C2937625  |
| U7             | 2   | 16-pin female header, 2.54mm (for the D32 Pro) | C18078137 |
| TFT0           | 1   | 10-pin (2x5) box header, 2.54mm           | -         |
| -              | 1   | 2.54mm jumper (for OW_VSEL0)              | -         |

- The box header (TFT0) is only needed if you are using a third-party TFT.
- JP1, on the back of the board, is a solder jumper that can be used in place of OW_VSEL0 and its jumper. Use one or the
  other, never both.


## Other Required Components

| Component                                                                | Qty |
|--------------------------------------------------------------------------|-----|
| [LOLIN D32 Pro](https://www.aliexpress.us/item/2251832696801305.html)    | 1   |
| [Ethernet cable](https://www.aliexpress.com/item/32694241950.html)       | 1   |
| [LOLIN TFT](https://www.aliexpress.us/item/2251832733414978.html)*       | 1   |
| [LOLIN TFT Cable](https://www.aliexpress.us/item/2251832662518722.html)* | 1   |

- \* Only required if you are using the LOLIN TFT. If using a third-party TFT, or no display, these can be omitted.
- There are many knock-off LOLIN boards sold by various sellers across the internet. Some of these may work, but
  purchasing directly from LOLIN is recommended.
- The ethernet cable is a standard, straight-through cable -- the same type included with most home routers.
- You will also need a [sensor board](https://github.com/thorrak/thorrak_hardware/tree/master/BrewPi%20Sensor%20Boards)
  and its components. This board does not have terminals for connecting temperature sensors directly.


## Build Notes

### Mains connections

| Terminal | Label on Board      | Connects To                        |
|----------|---------------------|------------------------------------|
| J3       | AC L / AC N         | Incoming mains (line and neutral)  |
| J1       | HEAT AC L / AC N    | Switched output for the heater     |
| J2       | COOL AC L / AC N    | Switched output for the cooler     |

There is no ground (earth) terminal on this board. Ground must be wired directly between your AC inlet and outlet.

### Sensor voltage

Use the jumper on OW_VSEL0 to connect the "OW" pin to either +5v or +3v3. The temperature sensors will not work without it.
Generally 5v is the best choice, but some sensors require 3v3. Start with 5v, and switch to 3v3 if your sensors do not
work.

### Screens

This board supports two screen types. Only use one at a time:

- The LOLIN TFT, connected to the D32 Pro with LOLIN's cable
- A third-party ILI9341 TFT, connected to the 10-pin box header

### Pinout

| Function         | GPIO |   | TFT Header | Signal | GPIO |
|------------------|------|---|------------|--------|------|
| OneWire data     | 13   |   | 1          | +5V    | -    |
| Heat relay       | 25   |   | 2          | MOSI   | 23   |
| Cool relay       | 26   |   | 3          | GND    | -    |
| Door sensor      | 34   |   | 4          | SCK    | 18   |
|                  |      |   | 5          | CS     | 14   |
|                  |      |   | 6          | LED    | 32   |
|                  |      |   | 7          | RESET  | 33   |
|                  |      |   | 8          | MISO   | 19   |
|                  |      |   | 9          | DC     | 27   |
|                  |      |   | 10         | T_CS   | 12   |

The RJ-45 jack uses pin 3 for sensor power, pin 4 for OneWire data, pin 5 for ground, and pin 6 for the door sensor.


## Case

I have a [3D-printable case](https://github.com/thorrak/thorrak_hardware/tree/master/BrewPi%20Containers/Main%20PCB%20Container/AIO)
for the all-in-one boards, which is also available through [Tindie](https://www.tindie.com/products/38070/). Any
enclosure that keeps the mains wiring safely covered can be used instead.


## Changelog

### v0.5

Changes from v0.2, the last version released in Eagle:

- Moved the design to KiCad
- **Relays are now active-high** (they were active-low), with pull-down resistors that keep them off whenever the
  microcontroller isn't driving the pins
- Replaced the optoisolators and NPN transistors in the relay circuits with AO3400A MOSFETs
- Added decoupling capacitors to each relay circuit
- Changed the varistor from an S14K350 to an S14K275
- Changed the fuses to a matching pair of 8A and 2A slow-blow fuses
- Shifted the mounting holes slightly (by about 0.5 mm or less)
