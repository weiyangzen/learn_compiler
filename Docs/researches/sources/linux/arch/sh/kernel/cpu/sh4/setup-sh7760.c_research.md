# Research: sources/linux/arch/sh/kernel/cpu/sh4/setup-sh7760.c

## Purpose
This file defines SH7760 platform setup: SCIF0-3 and TMU0 platform devices plus two interrupt-controller descriptors, one for the main internal sources and one for external IRQ pin mode.

## Important APIs/data structures
- `vectors`, `groups`, `mask_registers`, `prio_registers`: main interrupt-controller metadata.
- `vectors_irq` and `intc_desc_irq`: separate descriptor for external IRQ pin mode.
- `scif0_device` through `scif3_device` and `tmu0_device`: platform devices for serial and timer blocks.
- `sh7760_devices[]` and `sh7760_early_devices[]`: standard and early device arrays.

## Control flow
- Static data defines the internal interrupt map and the external IRQ-only map.
- `sh7760_devices_setup()` registers the platform devices via `platform_add_devices()` at `arch_initcall()` time.
- `plat_early_device_setup()` publishes the early subset for early serial and timer use.
- `plat_irq_setup_pins(int mode)` registers the external IRQ descriptor only when individual IRQ mode is requested.
- `plat_irq_setup()` always registers the main SH7760 interrupt controller.

## Dependencies
- Platform bus, SH SCI and timer support, and SH interrupt-controller helpers.
- Board code selecting the correct IRQ pin mode.
- Hard-coded SH7760 vector and resource layout.

## Integration points
- Serial and TMU drivers bind to the devices defined here.
- External IRQ behavior is split between `plat_irq_setup()` and `plat_irq_setup_pins()`.
- Early console and timer initialization depend on the early-device list.

## Risks
- Separate descriptors for main and external IRQ sources mean callers must invoke the right helper sequence.
- Four similar SCIF definitions create the usual resource-copy risk.
- Incorrect pin mode can leave external IRQs unregistered even when the internal controller works.

## Test/build signals
- Build signal is successful SH7760-only compilation and linkage.
- Runtime validation should include all four serial ports, timer interrupts, and external IRQ pin mode.
- Regressions likely appear as subtype-specific interrupt failures or missing early serial support.

