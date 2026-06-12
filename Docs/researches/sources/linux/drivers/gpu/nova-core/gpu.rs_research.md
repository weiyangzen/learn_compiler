# Research: sources/linux/drivers/gpu/nova-core/gpu.rs

## Purpose
This file describes supported GPU chipsets/architectures and builds the main per-GPU runtime object. It ties together device identification, early firmware completion, framebuffer sysmem flush registration, Falcon engines, and GSP startup.

## Important APIs and Data Structures
`Chipset` enumerates Turing, Ampere, and Ada IDs and exposes `ALL`, `name()`, `arch()`, and `needs_fwsec_bootloader()`. `Architecture` is a bounded enum. `Revision` and `Spec` represent hardware identity read from boot registers. `Gpu` owns the spec, BAR0 devres, `SysmemFlush`, GSP and SEC2 Falcon instances, and pinned `Gsp` runtime.

## Control Flow
`Gpu::new()` reads and validates chipset identity, waits for GFW completion, registers the sysmem flush page, constructs GSP and SEC2 Falcon abstractions, creates the GSP runtime object, and boots the GSP. `Spec::new()` rejects pre-Fermi hardware and derives the precise chipset from `NV_PMC_BOOT_42`. `unbind()` reacquires BAR0 and unregisters the sysmem flush page.

## Dependencies
This file depends on PCI device state, BAR0 MMIO, generated registers, `gfw`, Falcon support, framebuffer sysmem flush support, and GSP runtime/boot code. It also uses bounded enum helpers and Rust pin-init.

## Integration Points
`driver.rs` calls `Gpu::new()` during PCI probe and `Gpu::unbind()` during unbind. Chipset decisions feed Falcon HAL selection, framebuffer HAL selection, firmware path generation, FWSEC bootloader use, and GSP heap sizing.

## Risks
Unsupported chipsets fail probe with `ENODEV`. Ordering is critical: sysmem flush registration must precede Falcon reset, and GFW completion must precede significant setup. The chipset-to-architecture mapping and firmware path names are stable contracts; adding GPUs requires updating all dependent HAL and firmware decisions.

## Test/Build Signals
Signals include successful probe logs with chipset, architecture, and revision; rejection of unsupported GPUs; GFW wait success; sysmem flush registration; Falcon construction; and GSP boot completion with GPU name retrieval.
