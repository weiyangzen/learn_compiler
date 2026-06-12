# Research: sources/linux/drivers/input/joystick/sensehat-joystick.c

## Purpose
This platform driver exposes the Raspberry Pi Sense HAT joystick as an input key device. It reads a parent regmap register on IRQ and reports five directional/select buttons.

## Important APIs/data structures
`struct sensehat_joystick` stores the platform device, input device, previous button bitmap, and parent regmap. `keymap[]` maps register bits to `BTN_DPAD_DOWN`, `BTN_DPAD_RIGHT`, `BTN_DPAD_UP`, `BTN_SELECT`, and `BTN_DPAD_LEFT`.

## Control flow
`sensehat_joystick_probe()` allocates managed state, gets the parent regmap, allocates/configures the input device, registers it, obtains the platform IRQ, and requests a threaded IRQ. `sensehat_joystick_report()` reads register `0xf2`, XORs current and previous states, reports only changed keys, syncs, and stores the new state.

## Dependencies
The driver depends on the platform bus, parent regmap from the Sense HAT MFD or parent device, input core, threaded IRQs, firmware/OF matching, and bitmap helpers.

## Integration points
It matches OF compatible `raspberrypi,sensehat-joystick` and registers platform driver `sensehat-joystick`. The input device uses `BUS_I2C`, physical path `sensehat-joystick/input0`, and enables EV_REP.

## Risks
If the first IRQ happens after buttons are already held, only changed bits from the zero initial state are reported, which is intended but depends on register semantics. `bitmap_xor()` is used on single `unsigned long` values with `ARRAY_SIZE(keymap)` bits; this is compact but easy to break if key count grows beyond one word. A regmap read error returns `IRQ_NONE`, which may interact poorly with shared IRQ diagnostics.

## Test/build signals
Build with platform/input/regmap support and the Sense HAT parent. Runtime signals include successful parent regmap lookup, IRQ request, changed-key reports only, EV_REP presence, and correct key ordering from the five-bit register.
