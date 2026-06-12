# Research: sources/linux/drivers/gpu/nova-core/regs.rs

## Purpose

This file defines typed Nova GPU MMIO register wrappers and helper methods. It covers PMC identity registers, framebuffer sizing and protected-region registers, GSP queues and scratch registers, display VGA workspace state, fuse arrays, Falcon/FBIF control, and chip-specific display fuse registers.

## Important APIs/Data Structures

- `NV_PMC_BOOT_0` and `NV_PMC_BOOT_42` expose GPU architecture, implementation, and revision fields.
- `NV_PFB_PRI_MMU_LOCAL_MEMORY_RANGE`, `NV_USABLE_FB_SIZE_IN_MB`, and WPR2 registers compute usable framebuffer and protected-region bounds.
- `NV_PGC6_*` scratch registers expose GFW boot progress and BSI handoff state.
- `NV_PDISP_VGA_WORKSPACE_BASE` decodes a valid VGA workspace address.
- `NV_FUSE_OPT_FPF_*_UCODE1_VERSION` arrays expose fuse-programmed firmware versions.
- `NV_PFALCON_*`, `NV_PFALCON2_*`, and `NV_PRISCV_*` wrap Falcon and RISC-V control/status registers.
- Helper methods include `chipset()`, `usable_fb_size()`, `completed()`, `vga_workspace_addr()`, `mem_scrubbing_done()`, and Falcon DMA/engine helpers.

## Control Flow

- The `register!` macro expands typed register definitions with field accessors and writers.
- Higher-level code reads a register through `Bar0` or typed IO, then calls helper methods to interpret raw fields.
- `NV_PFALCON_FALCON_ENGINE::reset_engine()` toggles the engine reset bit, sleeps briefly, and clears reset.
- `NV_PFALCON_FALCON_DMATRFCMD::with_falcon_mem()` configures command bits according to target Falcon memory.

## Dependencies

- Kernel Rust `io::register` and `WithBase` infrastructure.
- Nova Falcon enums and base-address types from `crate::falcon`.
- Nova GPU `Architecture` and `Chipset` enums.
- `FromSafeCast` for architecture-safe byte/size conversion.
- Kernel time delay helpers for Falcon reset timing.

## Integration Points

- GPU probe uses PMC registers to identify architecture and chipset.
- Framebuffer management uses memory range and scratch registers to determine usable VRAM.
- Firmware and boot paths use PGC6 scratch, WPR2, fuse, Falcon, and RISC-V registers.
- HAL modules use chip-specific nested modules such as `gm107` and `ga100`.

## Risks

- Register offsets and bitfields are hardware ABI; incorrect values can misconfigure the GPU.
- `NV_PFALCON_FALCON_ENGINE::reset_engine()` uses a fixed 10 microsecond delay rather than polling for all hardware generations.
- Some register arrays are conservatively sized to one element because OpenRM does not specify actual size; future users may need validation before expanding usage.
- Chipset decoding depends on `Architecture` and `Chipset` enum coverage.

## Test/Build Signals

- Rust compilation validates generated field accessors and enum conversions.
- Probe logs that print `NV_PMC_BOOT_42` are useful for chipset decode issues.
- Runtime GSP/Falcon boot validates Falcon register definitions and helper behavior.
- Hardware tests should compare framebuffer size calculations with known board configurations, especially ECC and scratch-register paths.
