# Research: sources/linux/drivers/input/keyboard/ep93xx_keypad.c

## Purpose
This platform driver supports the Cirrus EP93xx matrix keypad controller. It configures debounce/prescale registers, registers an 8x8 matrix keymap, handles controller IRQs that can report one or two simultaneous keys, and supports wake IRQ setup.

## Important APIs/Data Structures
- `struct ep93xx_keypad`: input device, clock, debounce/prescale values, MMIO base, 64-entry keycode table, cached key1/key2 state, IRQ, and enabled flag.
- Register macros for `KEY_INIT`, `KEY_DIAG`, `KEY_REG`, debounce/prescale fields, key-present bits, and key capture fields.
- `ep93xx_keypad_irq_handler()`: decodes key capture register state and reports transitions between zero, one, and two key states.

## Control Flow
Probe gets IRQ, maps MMIO, acquires the clock, reads `debounce-delay-ms` and `cirrus,prescale`, allocates input, builds an 8x8 keymap, enables optional autorepeat, requests IRQ, registers input, stores drvdata, enables device wakeup, and registers the IRQ as wake source.

Input open configures the controller and enables the clock if not already enabled. Close disables the clock. Suspend/resume serialize on the input mutex, disabling the clock while suspended and restoring controller configuration if the input device remains open.

## Dependencies
- Platform/OF compatible `cirrus,ep9307-keypad`.
- MMIO, clock framework, matrix-keypad helpers, input core, PM sleep ops, and `dev_pm_set_wake_irq()`.

## Integration Points
- Registers platform driver `ep93xx-keypad`.
- Creates a host-bus input device named from the platform device.
- Uses standard matrix keymap properties for an 8x8 controller.

## Risks
- Hardware only tracks up to two keys; more complex rollover is not represented.
- `key1`/`key2` cached state must match hardware transitions or releases can be missed.
- Open path uses `clk_prepare_enable()` but resume uses `clk_enable()` after suspend used `clk_disable()`, so prepare state depends on previous open.
- Debounce and prescale values are read without explicit range validation beyond register masks.

## Test/Build Signals
- Build requires Cirrus EP93xx support headers, platform, MMIO, clock, PM wakeirq, and matrix-keypad support.
- Runtime tests should cover one-key, two-key, release transitions, open/close clock behavior, suspend/resume with wakeup, and keymap index correctness.
