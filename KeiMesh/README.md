# Licence 

This work is licensed under the [Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International License (CC BY-NC-ND 4.0)](https://creativecommons.org/licenses/by-nc-nd/4.0/).

### Usage Terms

The license terms are negotiable. You are free to use this work for non-commercial purposes without profit. If you receive compensation or profit from its use, please consider supporting me through [GitHub Sponsors](https://github.com/sponsors/valzzu).

# KeiMesh

KeiMesh is a compact T9 LoRa phone for Meshtastic, built around a promicro nRF52840 and an Elecrow LR1262.
It has an old school 12 key multi-tap keypad, a 128x64 OLED and a scroll wheel, so you can read and write messages without needing a phone.

> [!NOTE]
> V0.1 has been built and tested with the firmware below.
>
> Meshtastic support is not merged yet, see [firmware](#firmware).

<img src="./pics/assembled_top.jpeg" width="350"><img src="./pics/assembled_bottom.jpeg" width="350">
<img src="./pics/top.png" width="350"><img src="./pics/bottom.png" width="350">
<img src="./pics/top_layer.png" width="350"><img src="./pics/bottom_layer.png" width="350">
<img src="./pics/schema.png" width="700">

## Features

- promicro nRF52840
- Elecrow LR1262 LoRa module (SX1262) with SMA connector and ESD protection
- 12 key T9 keypad driven by its own CH32V003F4U6, talks to the nRF52 over I2C
- SH1106 128x64 I2C OLED
- WS-003CB scroll wheel with push button for moving around the menus
- 2.7kHz buzzer for notifications
- Reset button and slide power switch
- DW01A + HJ8205 battery protection
- JST PH 2.0 battery connector
- Battery voltage sensing (1M / 1.5M divider on P0.31)
- Switched 3.3V rail for the radio, screen and keypad
- Spare UART pads (no GPS on the board)

## Controls

Type with the keypad like on an old phone: tap a key again within 1s to cycle through its letters.
Turn the scroll wheel to move up and down, push it to select.

| Key    | Tap cycles through   | Hold           |
| ------ | -------------------- | -------------- |
| .,?!1  | `.,?!1-'":;()/`      | -              |
| abc2   | `abc2`               | Up             |
| def3   | `def3`               | -              |
| ghi4   | `ghi4`               | Left           |
| jkl5   | `jkl5`               | Enter          |
| mno6   | `mno6`               | Right          |
| pqrs7  | `pqrs7`              | -              |
| tuv8   | `tuv8`               | Down           |
| wxyz9  | `wxyz9`              | -              |
| DEL    | Backspace            | Esc            |
| _0     | space, `0`, `_`      | -              |
| #*@+   | `#*@+=&%$<>\`        | Shift: off → next letter → caps lock |

## Firmware

### Meshtastic

KeiMesh support (board variant + keypad driver) is in an open PR: [meshtastic/firmware#12663](https://github.com/meshtastic/firmware/pull/12663)

Until it is merged u can flash it straight from the browser with [suomenmeshverkot.net webflasher](https://meshflash.suomenmeshverkot.net), or get prebuilt firmware from my [custom builds repo](https://github.com/valzzu/meshtastic-custom-builds/tree/main/builds) (look for the `KeiMesh` folder under the newest release).

To build it yourself, check out the PR and run

    pio run -e keimesh

### Bootloader

KeiMesh has its own board in the [Meshtastic nRF52 bootloader](https://github.com/meshtastic/nRF52_Bootloader/pull/121) which shows the DFU status on the OLED.

### Keypad

The keypad runs its own firmware on the CH32V003, get it from [KeiMesh-Keypad-Firmware](https://github.com/valzzu/KeiMesh-Keypad-Firmware/releases).
The repo also has the full key map and I2C protocol (address `0x5E`).

You can flash it in two ways:

- **From the KeiMesh itself (no programmer):** fit jumper JP1, double tap reset on the promicro and copy `keimesh-keypad-flasher.uf2` onto the USB drive. Push the scroll wheel to flash, then copy the Meshtastic UF2 back on. Your Meshtastic settings, nodes and keys are kept.
- **With a WCH-LinkE:** connect it to the 3 pin PROG header (VCC, PROG, GND) and run `wlink flash keimesh-keypad.bin`

## Case

> [!NOTE]
> The case is still in progress, files will be added once it is done.

<img src="./pics/case.jpeg" width="350">

## Files

[Gerber](./Gerber_KeiMesh.zip)

[BOM](./BOM_KeiMesh_Elecrow_PCB1_2026-12-24.csv)

[PnP](./PickAndPlace_KeiMesh.csv)

## Assembly

Follow the step by step [guided assembly](https://sqtactical.github.io/mesh-configurator/?board=keimesh) with a 3D view of the board and the BOM.
