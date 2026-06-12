# Research: sources/linux/drivers/gpu/drm/radeon/si.c

## Purpose

`si.c` is the Southern Islands ASIC implementation for the Radeon DRM driver. It owns the generation-specific hardware bring-up and teardown path for Tahiti, Pitcairn, Verde, Oland, and Hainan GPUs: firmware selection and loading, memory controller setup, GART and VM enablement, graphics and compute command processor rings, interrupt handling, reset recovery, display watermark programming, RLC power management support, PCIe link programming, and UVD/VCE clock control.

The file is not a narrow helper. It is the central SI backend that binds common Radeon infrastructure to SI register programming and packet formats.

## Important APIs and Data Structures

- Public or cross-file entry points include `si_init`, `si_fini`, `si_resume`, `si_suspend`, `si_asic_reset`, `si_gpu_check_soft_reset`, `si_gfx_is_lockup`, `si_ib_parse`, `si_vm_init`, `si_vm_fini`, `si_vm_flush`, `si_pcie_gart_tlb_flush`, `si_vram_gtt_location`, `si_mc_load_microcode`, `si_get_allowed_info_register`, `si_get_xclk`, `si_get_temp`, `si_fence_ring_emit`, `si_ring_ib_execute`, `si_irq_set`, `si_irq_process`, `dce6_bandwidth_update`, `si_get_csb_size`, `si_get_csb_buffer`, `si_rlc_reset`, `si_init_uvd_internal_cg`, `si_set_uvd_clocks`, and `si_set_vce_clocks`.
- Static register tables include firmware declarations, `crtc_offsets`, `si_disp_int_status`, `verde_rlc_save_restore_register_list`, golden register sequences per chip family, memory-controller IO register arrays, clock-gating register sequences, and `verde_pg_init`.
- `struct dce6_wm_params` packages the display watermark calculation inputs: DRAM channels, memory and engine clocks, display clock, source width, active and blank timing, interlace/scaling state, number of heads, bytes per pixel, line-buffer size, and scaler taps.
- The code heavily mutates `struct radeon_device`: `rdev->config.si`, `rdev->mc`, `rdev->ring[]`, `rdev->vm_manager`, `rdev->irq`, `rdev->ih`, `rdev->rlc`, `rdev->pm`, firmware pointers, media feature flags, and scratch/writeback state.
- VM and command validation is centered on `struct radeon_ib` and `struct radeon_cs_packet`. `si_ib_parse` rejects packet0, accepts packet2, and dispatches packet3 validation to CE, graphics, or compute opcode allowlists.

## Control Flow

- Initialization starts in `si_init`. It reads and validates ATOM BIOS, posts the card if needed, programs golden registers, initializes scratch/surface/clock/fence state, reads memory-controller geometry through `si_mc_init`, initializes BO management, loads microcode if firmware pointers are absent, initializes PM, configures graphics, compute, DMA, UVD, VCE, and interrupt rings, creates the PCIe GART object, and then calls `si_startup`.
- `si_startup` is the runtime bring-up sequence. It enables PCIe Gen2/Gen3 and ASPM policy, creates the VRAM scratch page, programs MC apertures, loads MC firmware when DPM is not managing it, enables GART and VM context registers, initializes GPU tiling and shader/backend topology, initializes RLC BOs and writeback memory, starts fence drivers for GFX, CP1, CP2, DMA0, and DMA1, starts UVD/VCE if present, installs and enables IRQ/IH, initializes all rings, loads CP microcode, resumes CP and DMA engines, resumes media rings, initializes IB and VM managers, and finally initializes audio.
- Suspend and finish unwind the same hardware domains: PM/audio/VM, CP and DMA engines, UVD/VCE, power and clock gating, IRQ/IH, writeback, GART, RLC, IB, GEM/BO/fence, ATOM BIOS, and BIOS memory.
- Reset flow starts with `si_asic_reset`. It either performs `si_gpu_pci_config_reset` for hard reset or computes a soft reset mask with `si_gpu_check_soft_reset`, marks BIOS scratch hung, applies `si_gpu_soft_reset`, retries with PCI config reset when enabled, and clears the hung marker when the reset mask is gone.
- CP setup is split between `si_cp_load_microcode`, `si_cp_resume`, and `si_cp_start`. It halts rings, loads PFP/CE/ME firmware in old or new firmware format, configures ring buffers and read/write pointers, emits ME initialization packets, loads `si_default_state` from `si_blit_shaders.h`, clears graphics and compute context state, marks rings ready, and ring-tests them.
- VM setup enables 16 VM contexts. Context 0 maps the GART directly, contexts 1-15 are application VM contexts using one-level page tables. `si_vm_flush` emits PM4 packets to update a VM page-directory base, flush HDP, invalidate the VM context, wait for completion, and synchronize PFP to ME.
- Interrupt flow is `si_irq_init` -> `si_irq_set` -> `si_irq_process`. Initialization allocates the IH ring, resumes RLC, sets IH writeback and control registers, disables stale sources, and enables IH. Processing reads 16-byte IV entries, acknowledges display status, dispatches vblank/page-flip/hotplug/DP/UVD/VM fault/CP/DMA/thermal events, processes fences, queues deferred work, and advances the IH read pointer.
- Display watermarks are recomputed by `dce6_bandwidth_update`. It counts enabled CRTCs, adjusts paired line-buffer allocation, builds high-clock and low-clock watermark parameter sets, checks bandwidth and latency hiding, programs latency and priority registers, and stores line-time/watermark values for DPM.

## Dependencies

- Linux and DRM headers provide firmware loading, PCI helpers, allocation, vblank handling, and Radeon DRM definitions.
- Internal includes used directly by this file are `atom.h`, `clearstate_si.h`, `evergreen.h`, `r600.h`, `radeon.h`, `radeon_asic.h`, `radeon_audio.h`, `radeon_ucode.h`, `si_blit_shaders.h`, `si.h`, and `sid.h`.
- The file depends on common Radeon helpers for BIOS/ATOM, BO and GEM management, GART, VM manager, rings, fences, writeback, scratch registers, IRQ KMS, PM/DPM, audio, UVD/VCE, PCIe, and fixed-point display math.
- Hardware definitions come from SI register and packet macros, especially PM4 packet constructors, VM context registers, DMA/GFX reset bits, CP/RLC/IH registers, display interrupt registers, and PCIe PHY/port registers.
- The only local data dependency from this work item is `si_blit_shaders.h`, whose `si_default_state` and `si_default_size` are emitted by `si_cp_start`.

## Integration Points

- ASIC lifecycle callbacks call into `si_init`, `si_fini`, `si_resume`, `si_suspend`, and `si_asic_reset`.
- Ring infrastructure integrates through `si_fence_ring_emit`, `si_ring_ib_execute`, `si_gfx_is_lockup`, `si_ib_parse`, and the CP/DMA/UVD/VCE ring setup in startup.
- VM infrastructure integrates through `si_vm_init`, `si_vm_flush`, GART setup, and the packet parser that limits VM IB access to approved packets/registers.
- Interrupt infrastructure uses `si_irq_set` and `si_irq_process` for Radeon KMS events, fence completion, hotplug/DP work, thermal work, UVD, DMA, CP, and VM fault diagnostics.
- Power management integrates through DPM clock queries in watermark calculations, PM init/suspend/resume/fini, RLC clock/power gating controls, media PLL programming, and thermal IRQs.
- Display integration includes DCE6 line-buffer and watermark programming, vblank/page-flip handling, hotplug/DP events, and optional audio initialization.

## Risks

- The initialization order is tightly constrained. Scratch setup must precede MC programming; GART and GPU topology must be initialized before ring start; RLC buffers must exist before RLC power-gating setup; firmware must match chip family and format.
- Many register sequences are chip-family-specific magic values. Misclassifying a family, revision, or special firmware case can break boot, clocking, memory training, or power management.
- `si_ib_parse` is a security boundary for VM command submission. Any overly broad opcode or register allowance can expose privileged registers; any overly narrow allowance can break legitimate userspace command streams.
- Reset paths touch CP, DMA, RLC, MC, clocks, PCI bus mastering, and display. Incomplete quiescing can leave memory access active during reset, while overly aggressive reset can lose state needed for recovery.
- Interrupt handling assumes 16-byte IH entries, byte-based ring pointers, and careful acknowledgement order for display registers. Overflow recovery advances the read pointer and can drop events.
- Display watermark math uses fixed assumptions, including 4 bytes per pixel and hard-coded latencies. The comments already flag some approximations, so unusual modes or multi-head combinations are riskier.
- Firmware loading supports both legacy big-endian blobs and newer structured little-endian headers. Size, offset, or endian mistakes would corrupt microcode loading.

## Test and Build Signals

- Build signals are C compilation of the Radeon SI driver with the included headers and register macros, plus firmware symbol declarations for all SI chip families.
- Runtime bring-up signals include successful firmware requests, `PCIE GART ... enabled` logging, successful fence driver startup for CP/DMA/UVD/VCE rings, successful `radeon_ring_test` on GFX/CP1/CP2, `cayman_dma_resume` success, and successful IB/VM manager initialization.
- Error signals include `Failed to load firmware`, `Failed to load MC firmware`, `IH init failed`, ring initialization errors, `IB initialization failed`, `vm manager initialization failed`, `GPU fault detected`, `Invalid ... packet3`, `Packet0 not allowed`, and reset status logs.
- Hardware validation should exercise cold boot, resume, suspend, soft reset, hard reset fallback, GFX and compute IB submission, VM faults, DMA copies, display hotplug/vblank/page flip, UVD/VCE enablement, and DPM watermark changes.
- There are no local unit tests in this file; meaningful verification is primarily kernel build coverage plus hardware/runtime smoke tests on representative SI ASIC families.
