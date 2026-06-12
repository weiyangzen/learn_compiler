# Research: sources/linux/arch/sh/kernel/cpu/sh2a/setup-sh7206.c

## Purpose
This file implements SH7206 SoC setup by describing its interrupt topology and registering built-in SCIF, CMT, and MTU2 platform devices for later driver binding.

## Important APIs/data structures
- `vectors`, `groups`, `prio_registers`, and `mask_registers`: the interrupt controller description for SH7206.
- `scif0_device` through `scif3_device`: four serial controller platform devices.
- `cmt_device` and `mtu2_device`: timer devices used for clocksource/clockevent or peripheral timing roles.
- `intc_desc`: `DECLARE_INTC_DESC("sh7206", ...)` output passed to the IRQ core.

## Control flow
- Static interrupt metadata defines all IRQ sources, their grouping, and the priority/mask programming registers.
- `sh7206_devices_setup()` publishes the main platform devices during the `arch_initcall()` phase.
- `plat_irq_setup()` registers the interrupt controller.
- `plat_early_device_setup()` adds the early serial/timer devices for use before the full platform bus walk completes.

## Dependencies
- Generic platform-device infrastructure plus SH serial and timer framework headers.
- SH early-platform support for pre-driver device publication.
- MMIO and vector constants that assume the exact SH7206 block layout.

## Integration points
- Serial, CMT, and MTU2 drivers probe via the device names and resource tuples defined here.
- Architecture IRQ startup invokes `plat_irq_setup()` and consumes the declared controller tables.
- Early boot diagnostics depend on the early-device array including functional serial hardware.

## Risks
- The file is table-heavy and repetitive, which increases the chance of copy/paste resource mistakes.
- Interrupt grouping and priority data are opaque; regressions are hard to catch without hardware boot tests.
- There is no RTC device in this variant file, so consumers must not assume parity with nearby SH2A setup files.

## Test/build signals
- Successful kernel build for SH7206 confirms the tables and device declarations stay type-correct.
- Runtime signals include early serial output, successful SCIF probe, and working CMT/MTU2 interrupt service.
- Failures would show up as missing platform devices or nonfunctional interrupt-driven peripherals.

