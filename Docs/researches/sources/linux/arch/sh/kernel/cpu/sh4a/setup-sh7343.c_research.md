# Research: sources/linux/arch/sh/kernel/cpu/sh4a/setup-sh7343.c

## Purpose
Collects SH7343 platform bring-up data: platform-device descriptors for serial, I2C, UIO accelerators, and timers; an early-device list; and a full interrupt-controller description for the SoC.

## Important APIs/Data Structures
- The file defines `platform_device` instances for `scif0-3`, `iic0-1`, `vpu`, `veu`, `jpu`, `cmt`, and `tmu0`, with matching `plat_sci_port`, `uio_info`, and `sh_timer_config` payloads.
- `sh7343_devices[]` and `sh7343_early_devices[]` split normal and early boot registration.
- `vectors[]`, `groups[]`, `mask_registers[]`, `prio_registers[]`, `sense_registers[]`, `ack_registers[]`, and `intc_desc` describe the SH7343 interrupt topology.

## Control Flow
`plat_early_device_setup()` exposes the early console/timer subset through `sh_early_platform_add_devices()`. Later, `arch_initcall(sh7343_devices_setup)` sizes the UIO memory windows with `platform_resource_setup_memory()` and registers the full device array. Interrupt setup is separate: `plat_irq_setup()` registers `intc_desc`, which tells the generic SH INTC layer how to decode vectors, groups, masks, priorities, trigger sense, and acknowledgments.

## Dependencies
Depends on platform-device support, SH serial/timer/interrupt frameworks, and UIO helper types. The file references only hardware resources and platform-data contracts; actual driver implementations live elsewhere.

## Integration Points
Integrates with `sh-sci`, `i2c-sh_mobile`, UIO video/codec users, timer drivers, and the SH interrupt controller framework. Board code that selects SH7343 expects these devices and IRQ descriptors to appear exactly at the declared addresses and event vectors.

## Risks
The file hard-codes substantial platform topology, so stale resource maps or IRQ vectors would break probe or deliver interrupts to the wrong driver. The UIO accelerators rely on `platform_resource_setup_memory()` to size memory correctly before registration.

## Test/Build Signals
Build signal is successful architecture compilation with SH7343 support. Runtime signals include early serial/timer availability, successful registration of all listed devices, and functional interrupt delivery for grouped sources like DMAC, FLCTL, I2C, MMC, and USB.
