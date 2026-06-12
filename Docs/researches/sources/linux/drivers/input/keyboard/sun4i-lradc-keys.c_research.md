# Research: sources/linux/drivers/input/keyboard/sun4i-lradc-keys.c

## Purpose

This file implements the Allwinner LRADC key driver. It converts voltage levels from a low-resolution ADC resistor ladder into key events, supporting several SoC variants with different reference-voltage divisors and optional clock/reset resources.

## Important APIs/Data Structures

- `struct lradc_variant` captures Vref divisor and whether a clock/reset is required.
- `struct sun4i_lradc_keymap` maps a target voltage to a Linux keycode.
- `struct sun4i_lradc_data` stores device resources, regulator, optional clock/reset, keymap, current pressed key, computed Vref, and variant.
- `sun4i_lradc_load_dt_keymap()` parses child-node voltage/keycode mappings.
- `sun4i_lradc_irq()` converts keydown ADC samples to the closest configured key.

## Control Flow

Probe allocates state, loads the DT keymap, selects variant data, obtains optional clock/reset for newer variants, gets the `vref` regulator, allocates and configures input, maps registers, requests IRQ, registers input, and optionally sets the IRQ as a wake source. Input open enables the regulator, deasserts reset, enables the clock, computes effective Vref, programs sample timing and release/press interrupts, and enables the ADC. Close disables the ADC, masks interrupts, disables clock, asserts reset, and disables the regulator. The IRQ handler reports cached-key release on keyup, chooses the closest voltage mapping on keydown, reports the press, syncs, and clears interrupt status.

## Dependencies

The driver depends on OF child nodes, platform MMIO/IRQ resources, regulators, optional clocks and resets, PM wake IRQ helpers, and input core.

## Integration Points

It binds to `allwinner,sun4i-a10-lradc-keys`, `allwinner,sun8i-a83t-r-lradc`, and `allwinner,sun50i-r329-lradc`. DT children provide `channel`, `voltage`, and `linux,code`.

## Risks

Only channel 0 is supported. Voltage matching is nearest-neighbor without tolerance enforcement, so poor keymap spacing can misclassify keys. Release events do not include voltage, requiring cached key state.

## Test/Build Signals

Signals include regulator enable, optional reset/clock sequencing, keymap parse success, keydown ADC reads, keyup release of cached keycode, interrupt clearing, and wake IRQ setup for `wakeup-source`.
