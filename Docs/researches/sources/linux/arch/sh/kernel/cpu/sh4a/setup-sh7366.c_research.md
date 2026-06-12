# Research: sources/linux/arch/sh/kernel/cpu/sh4a/setup-sh7366.c

## Purpose
Encodes SH7366 platform setup: device tables for serial, I2C, USB host, UIO media blocks, and timers, plus the SoC interrupt-controller description and a placeholder NUMA-style memory hook.

## Important APIs/Data Structures
- Device descriptors cover `scif0`, one I2C controller, `r8a66597` USB host, `vpu`, `veu0`, `veu1`, `cmt`, and `tmu0`.
- `sh7366_devices[]` and `sh7366_early_devices[]` partition normal versus early registration.
- `vectors[]`, `groups[]`, `mask_registers[]`, `prio_registers[]`, `sense_registers[]`, `ack_registers[]`, and `intc_desc` define interrupt routing.

## Control Flow
`plat_early_device_setup()` publishes the early serial and timer devices first. `sh7366_devices_setup()` then sizes the UIO-backed media blocks and registers the full device list via `platform_add_devices()`. Separately, `plat_irq_setup()` installs `intc_desc`, and `plat_mem_setup()` currently contains only a TODO comment for node-1 memory registration.

## Dependencies
Uses the SH serial, timer, UIO, USB, and interrupt-controller frameworks, plus generic platform-device helpers. The USB host path depends on the `r8a66597` platform-data contract.

## Integration Points
Integrates architecture bring-up with `sh-sci`, `i2c-sh_mobile`, `r8a66597_hcd`, UIO media drivers, and the generic SH INTC layer. The early-device list is especially relevant for boot console and timer availability before full device registration.

## Risks
Like other setup files here, the device map is fully static, so address or vector drift becomes a runtime failure rather than a compile-time one. `plat_mem_setup()` is unfinished, which signals that memory-node features are either intentionally omitted or incomplete on this platform.

## Test/Build Signals
Build signal is successful SH7366 platform compilation. Runtime signals include early console/timer presence, USB host and media-device probe success, and correct interrupt handling for grouped sources like DMAC, FLCTL, I2C, and MMC.
