# Research: sources/linux/drivers/gpu/drm/radeon/ni.c

## Purpose

`ni.c` is the Northern Islands/Cayman ASIC bring-up and runtime support file for the Radeon DRM driver. It covers firmware loading, golden-register programming, memory-controller microcode upload, graphics engine initialization, PCIe GART and VM setup, CP ring setup, DMA coordination, GPU reset detection/recovery, UVD/VCE startup handoff, suspend/resume, and VM fault reporting.

## Important APIs/Data Structures

- `tn_smc_rreg()` / `tn_smc_wreg()` provide locked indirect SMC register access through `TN_SMC_IND_INDEX_0` and `TN_SMC_IND_DATA_0`.
- `ni_mc_load_microcode()` selects per-family IO MC register tables and uploads memory-controller firmware when GDDR5 MC training is stopped.
- `ni_init_microcode()` loads and size-validates PFP, ME, RLC, MC, and optional SMC firmware blobs by chip family.
- `cayman_get_allowed_info_register()` is a whitelist for userspace info-register reads.
- `cayman_gpu_init()` populates `rdev->config.cayman`, derives tiling/backend/SIMD layout, and writes many graphics, DMA, UVD, and cache configuration registers.
- `cayman_pcie_gart_enable()` / disable / fini program VM context 0 for GART and VM contexts 1-7 for per-process VM page tables.
- CP/ring helpers include `cayman_fence_ring_emit()`, `cayman_ring_ib_execute()`, `cayman_gfx_get_rptr()`, `cayman_gfx_get_wptr()`, `cayman_gfx_set_wptr()`, `cayman_cp_load_microcode()`, and `cayman_cp_resume()`.
- Reset helpers include exported `cayman_gpu_check_soft_reset()`, internal `cayman_gpu_soft_reset()`, `cayman_asic_reset()`, and `cayman_gfx_is_lockup()`.
- Lifecycle APIs include `cayman_init()`, `cayman_startup()`, `cayman_resume()`, `cayman_suspend()`, and `cayman_fini()`.
- VM APIs include `cayman_vm_init()`, `cayman_vm_decode_fault()`, `cayman_vm_flush()`, and empty `cayman_vm_fini()`.
- Static tables include golden register sequences, MC IO register tables, and the Trinity/Aruba RLC save-restore register list.

## Control Flow

Initial device setup enters `cayman_init()`: read/validate ATOM BIOS, post if needed, program golden registers, initialize scratch/surface/clock/fence/MC/BO layers, load firmware, initialize PM, create GFX and DMA rings, initialize UVD/VCE rings, create IH and GART structures, and call `cayman_startup()`.

`cayman_startup()` enables PCIe Gen2/ASPM, initializes VRAM scratch, programs MC, optionally uploads MC firmware if DPM is not controlling it, enables GART/VM, runs `cayman_gpu_init()`, initializes IGP RLC resources, writeback, fences, UVD/VCE, IRQ/IH, GFX/DMA rings, CP firmware, CP rings, DMA rings, UVD/VCE hardware, IB pool, VM manager, and audio.

Suspend tears down runtime pieces in reverse order: PM/audio/VM, CP/DMA, UVD, IRQ, writeback, and GART. Resume posts the card, re-applies golden registers, resumes PM, and re-runs startup. Final teardown releases PM, CP, DMA, IRQ, RLC, writeback, VM/IB, UVD/VCE, GART, scratch, GEM, fences, BOs, ATOMBIOS, and BIOS memory.

Reset flow starts with `cayman_gpu_check_soft_reset()`, which reads GRBM, DMA, SRBM, display, and VM L2 status registers to build a `RADEON_RESET_*` mask. `cayman_asic_reset()` either does a hard PCI config reset or performs soft reset, rechecks, and falls back to PCI config reset if engines remain hung.

## Dependencies

This file depends heavily on Radeon core structures and helpers from `radeon.h`, `radeon_asic.h`, `radeon_ucode.h`, `radeon_audio.h`, `evergreen.h`, `atom.h`, `nid.h`, and local `ni.h`/`ni_reg.h`. Runtime dependencies include firmware blobs under `radeon/<CHIP>_*.bin`, ATOM BIOS tables, register macros, ring/fence/IB/VM managers, UVD/VCE modules, IRQ/IH helpers, and PM/DPM callbacks.

## Integration Points

- Exports `cayman_gpu_check_soft_reset()` and `cayman_vm_decode_fault()` through `ni.h`; DMA lockup code in `ni_dma.c` calls the reset-mask helper.
- Calls `cayman_dma_resume()`, `cayman_dma_stop()`, and `cayman_dma_fini()` implemented in `ni_dma.c`.
- `ni_mc_load_microcode()` is externally referenced by `ni_dpm.c` so DPM can own MC firmware loading during power-management setup.
- Ring, fence, VM, IRQ, UVD, VCE, audio, PM, and memory-manager subsystems call into these ASIC functions through the Radeon ASIC callback table outside this file.
- VM flush and fault decoding integrate with the Radeon VM manager and interrupt fault path.

## Risks

- Firmware size checks are strict; a wrong blob disables initialization early.
- MC firmware is required for discrete NI devices, and missing MC firmware returns `-EINVAL` even if earlier acceleration startup partially succeeded.
- Register programming is family/device-ID specific; wrong Cayman versus Aruba paths can misconfigure tile pipes, backends, clocks, or RLC state.
- Reset handling intentionally clears MC from the mask because it is often busy rather than hung; this avoids unsafe resets but can hide a true MC fault.
- GART/VM setup uses saved context page-table base values; corruption here affects all VM contexts.
- CP ring start only marks CP0 ready and leaves CP1/CP2 disabled, so callers must respect ring readiness.

## Test/Build Signals

- Build signals are compile coverage of firmware names/sizes, register macros, and prototypes shared with `ni.h` and `ni_dma.c`.
- Runtime success logs include microcode loading messages, GART enabled messages, and absence of `cayman startup failed`, ring-test, firmware, IRQ, IB, VM, UVD, or VCE errors.
- Ring tests in `cayman_cp_resume()` and DMA startup are the main hardware smoke tests.
- Reset diagnostics print status registers and VM fault registers, providing signals when lockup recovery is exercised.
