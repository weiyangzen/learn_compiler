# Research: sources/linux/arch/sh/kernel/cpu/sh2a/setup-sh7269.c

## Purpose
This file provides the SH7269 SoC setup path. Like the SH7264 variant, it defines the interrupt controller tables and registers integrated SCIF, timer, RTC, and USB host devices, but targets the SH7269-specific interrupt map and resource layout.

## Important APIs/data structures
- `vectors`, `groups`, `prio_registers`, `mask_registers`: SH7269 interrupt-controller description covering DMAC, VDC4, SCIF grouped interrupts, storage, CAN, and media blocks.
- `scif0_device` through `scif7_device`: eight serial platform devices.
- `cmt_device`, `mtu2_device`, `rtc_device`, `r8a66597_usb_host_device`: timer/RTC/USB host device declarations.
- `intc_desc`: interrupt descriptor registered during platform IRQ setup.

## Control flow
- Static tables describe all interrupt sources, interrupt groups, and the controller register layout.
- Peripheral resource tables and platform devices are built for serial, timer, RTC, and USB host blocks.
- `sh7269_devices_setup()` publishes the full platform device list through `platform_add_devices()` and runs as an `arch_initcall()`.
- `plat_irq_setup()` registers the INTC description.
- `plat_early_device_setup()` advertises the early subset for early serial/timer access.

## Dependencies
- Platform-device core, SH SCI/timer APIs, and the R8A66597 USB host interface.
- SH early-platform and interrupt-controller helpers.
- Hard-coded SH7269 register addresses and vector assignments.

## Integration points
- Generic SH peripheral drivers bind to the devices emitted here based on name, ID, and resources.
- The IRQ subsystem consumes `intc_desc` before the peripheral drivers begin handling interrupts.
- Early console and timer initialization depend on the early-device list being correct.

## Risks
- SH7269 and SH7264 are structurally similar, so accidental cross-variant copying is a realistic maintenance risk.
- Static SCIF sub-interrupt declarations can fail in ways that only appear under RX/TX/error traffic.
- The file assumes clocks/pinmux are configured elsewhere; probe-time failures may be indirect and hard to attribute here.

## Test/build signals
- Build signal is correct compilation in SH7269-enabled kernels with USB host support.
- Boot signals include functional early serial, successful timer/RTC registration, and USB host driver binding.
- Hardware validation should confirm interrupt delivery for grouped SCIF and multimedia/storage blocks.

