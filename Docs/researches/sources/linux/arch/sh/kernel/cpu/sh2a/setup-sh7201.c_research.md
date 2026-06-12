# Research: sources/linux/arch/sh/kernel/cpu/sh2a/setup-sh7201.c

## Purpose
This file describes the SH7201 SoC's early board-independent platform setup. It declares the interrupt controller topology, instantiates built-in SCIF, RTC, and MTU2 platform devices, and wires them into the SH early-device and `arch_initcall()` boot paths.

## Important APIs/data structures
- `vectors`, `groups`, `prio_registers`, and `mask_registers`: encode the SH7201 interrupt controller layout for `DECLARE_INTC_DESC`.
- `scif0_device` through `scif7_device`: `platform_device` definitions for eight SCI/SCIF ports, each with `plat_sci_port` metadata and MMIO/IRQ resources.
- `rtc_device` and `mtu2_device`: platform devices for the RTC block and MTU2 timer block.
- `intc_desc`: the `DECLARE_INTC_DESC` result consumed by `register_intc_controller()`.

## Control flow
- Static tables map exception vectors, grouped PINT sources, interrupt priorities, and mask registers.
- `sh7201_devices_setup()` registers the normal platform device array with `platform_add_devices()` and runs via `arch_initcall()`.
- `plat_irq_setup()` registers the interrupt controller descriptor during architecture IRQ setup.
- `plat_early_device_setup()` publishes the early-device subset through `sh_early_platform_add_devices()` so serial/timer hardware can be used earlier in boot.

## Dependencies
- Linux platform bus support from `<linux/platform_device.h>`.
- SCI, timer, and RTC consumers via `<linux/serial_sci.h>` and `<linux/sh_timer.h>`.
- SH interrupt-controller helpers and early-platform hooks from architecture headers.
- Hard-coded register/IRQ values assume the SH7201 memory map.

## Integration points
- Serial drivers bind to the eight `sh-sci` platform devices created here.
- RTC and MTU2 drivers rely on the provided resources and IDs.
- Core SH IRQ setup calls `plat_irq_setup()`, while platform early-boot code calls `plat_early_device_setup()`.
- Clock, pinmux, and driver probe logic elsewhere depend on these devices appearing with the expected names and IDs.

## Risks
- Resource or IRQ mismatches would silently break early console, timers, or RTC interrupts.
- The file duplicates many near-identical SCIF definitions, so maintenance drift across ports is a realistic risk.
- The interrupt tables are entirely static; any silicon variant mismatch would be hard to diagnose at runtime.

## Test/build signals
- Build-time signal is successful compilation of the platform-device and INTC tables for SH7201-enabled configs.
- Boot-time smoke signals are early serial console availability, successful `platform_add_devices()`, and functioning RTC/MTU2 interrupts.
- Regressions would likely show as missing `sh-sci` probes or dead IRQ lines during bring-up.

