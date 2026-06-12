# Research: sources/linux/drivers/input/keyboard/nspire-keypad.c

## Purpose
TI-Nspire keypad controller driver. It configures continuous scanning over a fixed 8x11 matrix and reports changed matrix bits.

## Important APIs and Data Structures
`struct nspire_keypad` stores MMIO base, interrupt mask, input, clock, row shift, scan interval, row delay, current row state, and active-low flag. Register macros define scan mode, control, interrupt, data, GPIO, and unknown interrupt blocks.

## Control Flow
Probe reads `scan-interval`, `row-delay`, and optional `active-low`, gets clock and MMIO, disables keypad/GPIO interrupts, builds the keymap, requests IRQ, and registers input. Open enables the clock, converts microsecond delays into clock cycles, programs continuous scan mode and matrix dimensions, and enables interrupts. IRQ checks status, copies row state from MMIO, applies active-low inversion, diffs against cached rows, reports changed scan/key events, syncs, and acknowledges. Close disables interrupts, acknowledges pending status, and disables the clock.

## Dependencies
Depends on platform MMIO/IRQ resources, clock framework, OF properties, matrix keypad helpers, and input core.

## Integration Points
Platform driver `nspire-keypad`, compatible `ti,nspire-keypad`. The keymap uses standard matrix properties over the fixed 8x11 hardware dimensions.

## Risks
Clock-derived delay cycles are masked after `WARN_ON` overflow, so invalid timing can wrap. Unknown GPIO interrupts are disabled to avoid touchpad hangs, which may interact with shared hardware functions. No PM callbacks are defined.

## Test and Build Signals
Validate timing property parsing, clock enable/disable, interrupt masking/acknowledgement, active-low behavior, and matrix keymap reports for changed bits.
