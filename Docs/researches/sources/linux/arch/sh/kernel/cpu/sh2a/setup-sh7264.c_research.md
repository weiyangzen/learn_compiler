# Research: sources/linux/arch/sh/kernel/cpu/sh2a/setup-sh7264.c

## Purpose
This file is the SH7264 platform description. It defines the SoC's interrupt controller tables, publishes eight SCIF ports plus timer/RTC/USB host devices, and provides a small USB power-control helper used by the R8A66597 host block.

## Important APIs/data structures
- `vectors`, `groups`, `prio_registers`, `mask_registers`: dense interrupt metadata covering DMAC, VDC3, SCIF sub-interrupts, multimedia, storage, and system blocks.
- `scif0_device` through `scif7_device`: eight serial devices with `plat_sci_port` metadata and per-port IRQ resources.
- `cmt_device`, `mtu2_device`, `rtc_device`, `r8a66597_usb_host_device`: non-serial platform devices for timers, RTC, and USB host.
- `usb_port_power()`: board-independent callback toggled through the R8A66597 platform data.
- `intc_desc`: declared interrupt controller descriptor registered in `plat_irq_setup()`.

## Control flow
- Static data first defines vectors, groups, priority registers, and mask registers for the SH7264 interrupt fabric.
- Device resources and platform-data structs are assembled for each peripheral block.
- `sh7264_devices_setup()` registers the full device array with `platform_add_devices()` at `arch_initcall()` time.
- `plat_irq_setup()` installs the interrupt controller, and `plat_early_device_setup()` publishes the early-device subset.
- `usb_port_power()` is invoked later by the USB host driver via platform data rather than during setup itself.

## Dependencies
- Linux platform bus, SH SCI/timer support, and the R8A66597 USB host API.
- SH early-platform device helpers and interrupt-controller registration helpers.
- Fixed MMIO windows and IRQ encodings tied to SH7264 hardware.

## Integration points
- SCI, timer, RTC, and USB host drivers bind directly to the platform devices instantiated here.
- The USB host driver consumes the `usb_port_power()` callback through its platform data.
- IRQ core code uses `intc_desc` to program the interrupt controller before driver probes begin.

## Risks
- This file mixes many subsystems in one table-heavy source, so IRQ/resource drift is a real maintenance hazard.
- USB host behavior depends on the correctness of the callback and associated resource block; failures can appear as probe-time or runtime USB power issues.
- The grouped SCIF interrupt model means one misdeclared vector can affect break/error/RX/TX handling together.

## Test/build signals
- Build signal is successful compilation with SH7264 and R8A66597 support enabled.
- Runtime smoke tests include early serial availability, timer tick operation, RTC interrupts, and USB host probe/power sequencing.
- Missing `platform_add_devices()` output or dead SCIF IRQs would indicate a bad regression in this file.

