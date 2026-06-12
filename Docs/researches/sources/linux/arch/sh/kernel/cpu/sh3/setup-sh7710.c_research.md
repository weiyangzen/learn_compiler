# Research: sources/linux/arch/sh/kernel/cpu/sh3/setup-sh7710.c

## Purpose
This file handles SH7710 platform setup by registering RTC, two SCIF ports, TMU0, and the SH7710 interrupt-controller description.

## Important APIs/data structures
- `vectors` and `prio_registers`: SH7710 interrupt source mapping.
- `rtc_device`, `scif0_device`, `scif1_device`, `tmu0_device`: platform devices used by generic drivers.
- `sh7710_sci_port_ops`: serial pin-initialization hooks attached to the SCIF platform data.
- `intc_desc`: interrupt-controller descriptor registered in `plat_irq_setup()`.

## Control flow
- Static interrupt tables define vectors and priorities.
- `sh7710_devices_setup()` registers the platform-device array at `arch_initcall()` time.
- `plat_early_device_setup()` publishes the early-device subset.
- `plat_irq_setup()` installs the SH7710 interrupt controller.

## Dependencies
- Linux platform bus and SH SCI/TMU/RTC support.
- SH7710 serial pin helper from `serial-sh7710.c`.
- Hard-coded SH7710 MMIO and IRQ assignments.

## Integration points
- Shared with SH7712 in the makefile, so both variants consume the same device/topology assumptions.
- SCI, RTC, and timer drivers bind to the platform devices declared here.
- IRQ setup and early-device publication are part of the early architecture boot path.

## Risks
- Reuse for SH7712 increases the blast radius of any changes.
- Serial pin behavior depends on the external helper, so debugging may span files.
- Static IRQ tables again mean hardware mismatches fail late and opaquely.

## Test/build signals
- Build signal is correct selection for SH7710/SH7712 kernels.
- Runtime checks include early serial, RTC probe, timer tick, and interrupt delivery.
- A mismatch between this file and SH7712 hardware would likely appear only on that subtype at runtime.

