# Research: sources/linux/drivers/platform/x86/pcengines-apuv2.c

## Purpose
This driver enables GPIO, front-panel LEDs, and a polled front button on PC Engines APU2/APU3/APU4 boards. It is board glue: DMI identifies supported boards, software nodes describe GPIO consumers, and platform devices are registered for the AMD FCH GPIO, `leds-gpio`, and `gpio-keys-polled` subsystems.

## Important APIs/Data Structures
`board_apu2` is an `amd_fch_gpio_pdata` describing seven FCH GPIO registers and names. Software nodes model the GPIO chip, three active-low LEDs, and the front button. `apu_gpio_dmi_table` maps multiple legacy and mainline BIOS board-name spellings to the same board data.

## Control Flow
`apu_board_init()` finds the first matching DMI entry. It registers the software node group, creates the AMD FCH GPIO platform device with board data, creates a `leds-gpio` child, then creates a `gpio-keys-polled` child. Error paths unwind in reverse order. `apu_board_exit()` unregisters keys, LEDs, GPIO, and software nodes.

## Dependencies
The file depends on DMI, platform-device registration, software node/property APIs, GPIO machine/property helpers, input event codes, and `gpio-amd-fch` platform data. It declares a soft dependency on the GPIO, LED, and polled-key platform drivers.

## Integration Points
The registered GPIO chip node is referenced by LED and key software-node GPIO properties. LED labels become standard LED class names such as `apu:green:1`; the front button reports `KEY_RESTART` through `gpio-keys-polled`.

## Risks
DMI matching is string-sensitive, so new firmware names require explicit additions. The driver assumes the APUv2/v3/v4 GPIO register layout and intentionally excludes APUv1. Failure to register software nodes or any platform device prevents later devices from appearing.

## Test/Build Signals
Build requires platform x86, GPIO software-node support, and AMD FCH GPIO platform data. Runtime validation is visible through GPIO chip registration, three LED class devices, and one polled input device on matching PC Engines boards.
