# Research: sources/linux/include/linux/mfd/khadas-mcu.h

## Purpose
This header defines the Khadas system-control MCU register map, board ID values, and parent state shared by Khadas MCU MFD child drivers.

## Important APIs/Data Structures
Register constants cover vendor/user passwords, MAC address, unique ID, firmware version, device number, factory test, boot mode and wake enables, key/LED modes, shutdown, MAC switch, sleep mode, IR codes, USB/PCIe switch, user data, power-off/password/check commands, shutdown status, WOL init, and fan status/control. The anonymous enum defines board IDs for VIM1, VIM2, VIM3, Edge, and Edge-V. `struct khadas_mcu` stores device and regmap pointers.

## Control Flow
The parent exposes MCU registers through regmap. Consumers read identity/version/MAC data, configure boot and wake sources, control LED/key/fan/power-off behavior, and issue write-only command registers for password checks, shutdown, or WOL initialization.

## Dependencies
It depends on device and regmap types from including code. The header itself is macro-only plus a small state struct.

## Integration Points
Khadas platform, nvmem/MAC, poweroff/reboot, fan, LED, wakeup, and board-identification drivers share this register map and parent state.

## Risks
Several registers are write-only commands with irreversible effects such as power-off or password checks. User data and MAC switching are persistent/platform-visible. Board ID handling must avoid applying VIM-specific behavior to Edge-class boards.

## Test/Build Signals
Build signal is compilation of Khadas MCU parent and children. Runtime signals include readable version/device/MAC/USID registers, successful regmap transactions, correct board ID detection, working wake/LED/fan controls, and controlled power-off command behavior.
