# Research: sources/linux/arch/sh/boards/mach-highlander/psw.c

## Purpose
This file wires push-switch or power-switch events into Linux input or platform-device style handling. It is board glue for reporting physical buttons that are implemented outside the SoC core.

## Important APIs/data structures
Key functions include `psw_irq_handler`. Important platform devices are `s2_switch_device`, `s3_switch_device`, `s4_switch_device`. Resource tables include `psw_resources`. Notable kernel-facing APIs used here are `platform_add_devices`, `module_init`.

## Control flow
This file follows a narrow subsystem-driven flow: initialization registers the hook or device, then later subsystem callbacks perform focused MMIO or GPIO work in response to userspace, driver probes, or hardware events.

## Dependencies
Key header dependencies are `linux/io.h`, `linux/module.h`, `linux/interrupt.h`, `linux/platform_device.h`, `mach/highlander.h`, `asm/push-switch.h`. It also depends on kernel services reached through `platform_add_devices`, `module_init`. Most board files here are also coupled to fixed physical addresses, GPIO numbers, IRQ definitions, and platform data declared by SH machine headers.

## Integration points
Integration happens at the boundary between SH board code and generic kernel subsystems: device registration reaches `s2_switch_device`, `s3_switch_device`, `s4_switch_device`; module-style entry uses `module_init`/`module_exit`.

## Risks
The code is tightly coupled to fixed board wiring, so stale addresses, GPIO numbers, or IRQ mappings are the primary regression risk. Because most symbols are static board glue, automated coverage is usually thin and runtime validation depends on the specific board revision being available.

## Test/build signals
Test and build signals are mostly board-level rather than unit-level: expected devices should register, notably `s2_switch_device`, `s3_switch_device`, `s4_switch_device`; module insertion and ioctl or char-device behavior should work at runtime.
