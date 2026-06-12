# Research: sources/linux/arch/sh/kernel/cpu/sh3/setup-sh770x.c

## Purpose
This file provides the shared platform setup for the SH7706/7707/7708/7709 family, registering common RTC, three SCIF ports, TMU0, and the shared interrupt-controller description.

## Important APIs/data structures
- `vectors` and `prio_registers`: interrupt-controller data for the SH770x family.
- `rtc_device`, `scif0_device`, `scif1_device`, `scif2_device`, `tmu0_device`: shared platform devices.
- `sh770x_sci_port_ops`: serial pin-setup hooks wired into the SCIF platform data.
- `intc_desc`: shared INTC descriptor declared as `"sh770x"`.

## Control flow
- Static tables model the shared SH770x interrupt sources and priorities.
- `sh770x_devices_setup()` registers the platform devices via `platform_add_devices()` and runs as an `arch_initcall()`.
- `plat_early_device_setup()` publishes the same set early in boot.
- `plat_irq_setup()` registers the shared interrupt controller.

## Dependencies
- Platform-device core plus SH SCI, TMU, and RTC drivers.
- Shared serial pinmux logic from `serial-sh770x.c`.
- Correct hardware commonality across all mapped SH770x subtypes.

## Integration points
- Used for several Kconfig CPU subtypes through the SH-3 makefile.
- The shared setup reduces code duplication but couples multiple chips to the same resources and IRQ layout assumptions.
- Common SH-3 probe code identifies the exact CPU, while this file handles the shared peripheral layout.

## Risks
- Because multiple subtypes reuse this one file, a change for one chip can regress another.
- Resource and IRQ assumptions must hold across all mapped variants.
- Early-device publishing means mistakes can break both early boot and normal driver probe.

## Test/build signals
- Build signal is successful compilation for all subtype configs that select this file.
- Runtime validation should cover at least one board from each mapped subtype family.
- Cross-subtype regressions in serial, RTC, or TMU behavior are the main risk surface.

