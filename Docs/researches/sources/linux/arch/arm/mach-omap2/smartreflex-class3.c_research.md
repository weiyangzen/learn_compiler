# Research: sources/linux/arch/arm/mach-omap2/smartreflex-class3.c

## Purpose
This file registers the OMAP SmartReflex class-3 policy implementation, wiring platform voltage-scaling callbacks into the generic SmartReflex framework.

## Important APIs/data structures
- `sr_class3_enable()` calls into `sr_enable()`, `sr_configure_errgen()`, `sr_configure_minmax()`, and `sr_notifier_control()`.
- `sr_class3_disable()` disables notifiers and SmartReflex, optionally requesting voltage reset behavior.
- `sr_class3_configure()` currently returns success without extra setup.
- `class3_data` is the `struct omap_sr_class_data` registered at init.
- `sr_class3_init()` registers the class handler through `sr_register_class()`.

## Control flow
At init time, `sr_class3_init()` registers `class3_data`. When the SmartReflex framework activates a class-3 instance, it calls the enable/configure/disable hooks in this file. Enable programs error generation and min/max behavior before enabling notifiers; disable reverses the sequence.

## Dependencies
- Includes `<linux/power/smartreflex.h>`, `soc.h`, and `voltage.h`.
- Relies on the generic SmartReflex core to invoke its callbacks.

## Integration points
- Voltage-management code and SmartReflex framework use `class3_data` as the per-class policy implementation.
- `soc.h` can inform surrounding PM code about the supported OMAP family, though this file itself is small.

## Risks
- The implementation is thin and delegates almost everything to lower layers, so failures will usually surface indirectly.
- Enable/disable ordering matters because notifier control is coupled to the hardware enable state.

## Test/build signals
- Compile-time signal through successful SmartReflex class registration code.
- Runtime signal is SmartReflex class-3 instances enabling, adjusting voltage-monitoring behavior, and disabling cleanly.
