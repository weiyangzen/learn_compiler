# Research: sources/linux/drivers/input/keyboard/imx_keypad.c

## Purpose
i.MX keypad port driver for an 8x8 matrix controller. It scans enabled rows and columns, debounces matrix state with a timer, and reports matrix scan/key events.

## Important APIs and Data Structures
`struct imx_keypad` holds clock, input device, MMIO base, IRQ, debounce timer, enabled masks, keycodes, and stable/unstable matrix state arrays. Register macros cover `KPCR`, `KPSR`, `KDDR`, and `KPDR`. It uses `matrix_keypad_build_keymap()` and `MATRIX_SCAN_CODE()`.

## Control Flow
Probe maps registers, gets the clock, builds the keymap, derives enabled row/column masks, inhibits hardware, requests the IRQ, and registers input. Open enables the clock and configures the controller. The IRQ disables keypad interrupts and schedules a short timer. The timer scans each enabled column, waits for three unchanged scans, emits changed events, then either re-enables press interrupts or schedules continued scans for held keys and enables release interrupts. Close cancels the timer, inhibits hardware, and disables the clock.

## Dependencies
Depends on platform IRQ/resources, clock framework, MMIO accessors, timers, input matrix helpers, OF match `fsl,imx21-kpp`, and system sleep PM.

## Integration Points
Platform driver `imx-keypad`; device tree supplies `linux,keymap`, row/column data through matrix helpers, and wakeup capability through generic PM.

## Risks
Hardware sequencing uses tight microsecond delays and assumes electrical behavior of open-drain columns. Suspend disables clocks while preserving wake interrupt semantics, so ordering around enabled input state matters. The all-rows-active sanity check can reject boot with stuck keys.

## Test and Build Signals
Test by probing with a valid keymap, opening the input device, checking `MSC_SCAN` and key events, verifying debounce with held/multiple keys, and suspend/resume wake behavior.
