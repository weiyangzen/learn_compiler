# Research: sources/linux/drivers/input/keyboard/jornada720_kbd.c

## Purpose
IRQ-driven keyboard driver for HP Jornada 710/720/728. It reads pending scan codes from the Jornada SSP interface and reports them through input.

## Important APIs and Data Structures
`jornada_std_keymap` is a 128-entry scan-code map. `struct jornadakbd` holds a private copy of that map and the input device. The hardware interface is the board-specific `jornada_ssp_start()`, `jornada_ssp_inout()`, `jornada_ssp_byte()`, and `jornada_ssp_end()` API.

## Control Flow
Probe obtains the platform IRQ, allocates state/input, copies the keymap, sets key capabilities, requests a falling-edge IRQ, and registers input. The IRQ handler starts SSP, sends `GETSCANKEYCODE`, reads a count byte, then consumes each encoded key byte. Bit 7 indicates release; low 7 bits select the scan code.

## Dependencies
Depends on Jornada board support in `<mach/jornada720.h>`, platform IRQ resources, and the input subsystem.

## Integration Points
Platform driver `jornada720_kbd`; exposes `HP Jornada 720 keyboard` as a `BUS_HOST` input device. The board SSP layer is the only hardware data source.

## Risks
The IRQ handler performs synchronous SSP transfers and calls `input_sync()` per key byte. Keymap zeros are still initially set then cleared only for `KEY_RESERVED`. Protocol failure logs debug output but otherwise treats the interrupt as handled.

## Test and Build Signals
Runtime signals include successful IRQ acquisition, SSP command acknowledgement, correct count/key byte handling, and press/release reporting for scan-code bit 7 semantics.
