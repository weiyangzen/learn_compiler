# Research: sources/linux/drivers/input/misc/max7360-rotary.c

## Purpose
`max7360-rotary.c` is a platform child driver for the MAX7360 rotary encoder block. It reports signed rotary counter changes as either relative input events or accumulated absolute-axis positions.

## Important APIs/Data Structures
`struct max7360_rotary` stores the input device, parent regmap, debounce value, current position, configured step count, axis code, relative/absolute mode, and rollover behavior. It uses MAX7360 register definitions from `linux/mfd/max7360.h` and `FIELD_PREP()` to program debounce and interrupt-count configuration.

## Control Flow
Probe gets the parent regmap, retrieves the parent fwnode IRQ named `inti`, reads parent properties for axis, steps, rollover, relative-axis mode, and debounce delay, allocates an input device, sets REL or ABS capability, requests a shared threaded IRQ, registers input, programs rotary hardware, and configures the IRQ as a wake source. The IRQ handler reads `MAX7360_REG_RTR_CNT`, ignores zero counts, sign-extends the 8-bit value, updates relative or absolute state, reports the event, and syncs.

## Dependencies
The driver depends on the MAX7360 MFD parent for regmap and IRQ routing, the platform bus, fwnode/device properties, input, threaded IRQs, and wake IRQ helpers.

## Integration Points
Properties are read from the parent device rather than the platform child, which is important for devicetree layout. Input integration supports configured `linux,axis`, `rotary-encoder,steps`, `rotary-encoder,rollover`, `rotary-encoder,relative-axis`, and `rotary-debounce-delay-ms`. PM wake integration uses `device_init_wakeup()` and `dev_pm_set_wake_irq()`.

## Risks
The IRQ name and properties must be present on the parent fwnode, so mismatched MFD bindings can fail probe. Absolute-axis max is set to `steps`, while internal clamping/rollover uses `steps - 1`, which tests should verify for off-by-one behavior. Debounce values beyond the MAX7360 mask are rejected. Shared IRQ handling returns `IRQ_NONE` for read failures or zero counts, so noisy shared lines should be expected.

## Test/Build Signals
Build signals include MAX7360 MFD headers, regmap, input, property, and wakeirq support. Runtime checks should cover relative and absolute modes, rollover and clamped positions, signed counter values, debounce programming, wake IRQ setup, and removal clearing wake IRQ state.
