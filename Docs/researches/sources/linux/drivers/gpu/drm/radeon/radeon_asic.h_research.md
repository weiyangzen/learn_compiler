# Research: sources/linux/drivers/gpu/drm/radeon/radeon_asic.h

## Purpose

`radeon_asic.h` is the cross-family declaration hub for Radeon ASIC-specific implementations. It declares the functions, save-state structures, and helper APIs that `radeon_asic.c` uses to populate per-family callback tables, and that other Radeon driver code can call for family-specific behavior. The header organizes the driver by hardware generations from legacy R100 through CIK/Kaveri, plus UVD and VCE media blocks.

## Important APIs and Data Structures

The file declares common clock and backlight helpers:

- Legacy and AtomBIOS engine/memory clock getters and setters.
- Legacy and AtomBIOS clock-gating setters.
- AtomBIOS and legacy backlight get/set helpers.

It defines small save-state structures used by memory-controller stop/resume paths:

- `struct r100_mc_save`
- `struct rv515_mc_save`
- `struct evergreen_mc_save`

Most of the file is grouped prototype blocks for:

- Legacy R100/R200/R300/R420/RS/RV families: initialization, suspend/resume, reset, command processor, PCI/PCIe/IGP GART, IRQ, display, hotplug, PLL/MC register access, command submission parsing, copy blits/DMA, page flips, and power-management hooks.
- R600/RV6xx/RS780/RV770: PCIe GART, DMA rings, CP/DMA copy engines, HDMI/audio support, UVD clocks, temperature, dynamic power management, ring pointer accessors, and allowed-info-register validation.
- Evergreen/Sumo/BTC/Cayman/Trinity: newer display, VM, DMA VM page update helpers, UVD versions, VCE support, DPM callbacks, and fan/performance-level reporting.
- Southern Islands (`si`) and CIK/Kaveri (`cik`, `ci`, `kv`): VM, SDMA, compute/gfx ring helpers, UVD/VCE clocks, temperature, DPM, fan control, and power-gating hooks.
- UVD and VCE version-specific ring pointer, initialization, firmware, fence, semaphore, IB, and buffer-size functions.

## Control Flow

This header has no executable control flow. Its organization mirrors the initialization flow in `radeon_asic.c`: each hardware generation block declares the functions that can be assigned into `struct radeon_asic` and `struct radeon_asic_ring` callback groups. The save-state structures support control flows in implementation files where memory controllers are stopped around mode changes or resume and later restored.

The declarations also encode capability progression. Older families expose one graphics ring and legacy display/power helpers. R600 adds DMA, PCIe GART, interrupt-handler ring, HDMI/audio, UVD clocking, and DPM. Cayman and later add VM page table helpers. Trinity, Southern Islands, and CIK add VCE and compute/SDMA-oriented entry points.

## Dependencies

The header assumes core Radeon types are already visible from including context: `struct radeon_device`, `struct radeon_ring`, `struct radeon_fence`, `struct radeon_ib`, `struct radeon_cs_parser`, `struct radeon_cs_packet`, `struct radeon_bo`, `struct radeon_mc`, `struct radeon_encoder`, `struct radeon_semaphore`, `struct radeon_ps`, and Radeon enums such as `enum radeon_hpd_id` and `enum radeon_dpm_forced_level`. It also references DRM/kernel types including `struct drm_display_mode`, `struct drm_encoder`, `struct dma_resv`, `struct seq_file`, fixed-width integer aliases, and `bool`.

## Integration Points

`radeon_asic.c` is the main consumer: it includes this header and assigns the declared functions into static ASIC tables. Family implementation files are the producers that must define these prototypes. The rest of the driver reaches those implementations indirectly through `rdev->asic`, through command-submission parser hooks, through media ring helpers, or through direct declarations for generation-specific setup and teardown. The header is therefore a compile-time integration contract across the Radeon driver's family-specific source files.

## Risks

Because this is a declaration hub, signature drift is the main risk. Any mismatch between prototypes and implementation definitions breaks compilation or, worse, encourages incorrect callback assignments if compatible signatures have different semantics. The header also exposes many generation-specific functions globally inside the driver, which can make it easy for callers to bypass the ASIC dispatch layer. Large grouped sections increase maintenance risk when adding new hardware or moving functions between generations. The save-state structures must match the register sets actually saved by their implementations.

## Test and Build Signals

The strongest signal is a full Radeon build: missing implementations, stale signatures, wrong return types, or missing type definitions should be caught at compile time. Link-time failures identify prototypes declared here but not provided by family source files included in the build. Runtime validation comes indirectly through `radeon_asic_init()` selecting tables whose callbacks all resolve and then through ring tests, IB tests, suspend/resume, VM updates, DPM transitions, UVD/VCE initialization, display hotplug, and page-flip paths for each family.
