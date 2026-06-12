# Research: sources/linux/drivers/input/keyboard/max7359_keypad.c

## Purpose
I2C driver for the MAX7359 key switch controller. It maps 8x8 FIFO events into Linux matrix key events and manages controller sleep timing.

## Important APIs and Data Structures
`struct max7359_keypad` stores the 64-entry keycode matrix, input device, and I2C client. Register and bit macros cover FIFO, config, debounce, interrupt, key repeat, and sleep/autosleep settings.

## Control Flow
Probe requires a nonzero IRQ, performs a FIFO read as a detect check, allocates input/state, builds the keymap from platform data, requests a low-trigger threaded IRQ, registers input, initializes controller registers, and enables wakeup. The IRQ reads one FIFO byte, decodes row, column, and release bit, reports `MSC_SCAN` and key state, then syncs. Open sets short autosleep; close and suspend set long autosleep. Resume restores short autosleep and wake IRQ state.

## Dependencies
Depends on I2C SMBus byte operations, matrix keypad helpers, platform keymap data, threaded IRQs, input core, and simple PM ops.

## Integration Points
I2C driver `max7359`; platform data supplies keymap. It exposes a `BUS_I2C` input device and uses device wakeup for suspend.

## Risks
IRQ handler reads only one FIFO event per interrupt, so burst handling depends on hardware reasserting IRQ. Detect check only logs FIFO value and does not verify the expected idle value. Negative FIFO reads are not explicitly handled in the IRQ decoder.

## Test and Build Signals
Validate register writes, keymap construction, press/release FIFO decoding, autosleep changes on open/close/suspend/resume, and wakeup IRQ behavior.
