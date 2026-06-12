# Research: sources/linux/drivers/gpu/drm/radeon/evergreen.c

## Purpose

`evergreen.c` is the Radeon DRM ASIC support implementation for Evergreen/BTC-era GPUs and related Fusion/APU variants. It programs low-level hardware registers for memory controller setup, display controller behavior, command processor startup, interrupt handling, reset recovery, power-management hooks, hotplug detection, PCIe link management, RLC setup, UVD setup, and display bandwidth watermarks.

The file is not a compiler component; within this source subset it is a dense example of kernel driver control flow around hardware initialization, register sequencing, firmware loading, and interrupt dispatch.

## Important APIs and Data Structures

- Indirect register accessors:
  - `eg_cg_rreg()` / `eg_cg_wreg()` serialize clock-generator indirect register access through `rdev->cg_idx_lock`.
  - `eg_pif_phy0_rreg()` / `eg_pif_phy0_wreg()` and `eg_pif_phy1_rreg()` / `eg_pif_phy1_wreg()` serialize PIF PHY indirect register access through `rdev->pif_idx_lock`.
- Initialization and lifecycle:
  - `evergreen_init()`, `evergreen_startup()`, `evergreen_resume()`, `evergreen_suspend()`, and `evergreen_fini()` form the main device lifecycle.
  - `evergreen_gpu_init()` populates `rdev->config.evergreen` per chip family and writes the major graphics block defaults.
  - `evergreen_init_golden_registers()` applies chip-family-specific register tables through `radeon_program_register_sequence()`.
- Memory and address translation:
  - `evergreen_mc_init()`, `evergreen_mc_program()`, `evergreen_mc_stop()`, `evergreen_mc_resume()`, and `evergreen_mc_wait_for_idle()` own memory-controller sizing, blackout, aperture programming, and display-safe transitions.
  - `evergreen_pcie_gart_enable()`, `evergreen_pcie_gart_disable()`, `evergreen_pcie_gart_fini()`, and `evergreen_pcie_gart_tlb_flush()` manage the PCIe GART page table and GPU VM context 0.
  - `evergreen_agp_enable()` configures VM/TLB behavior for AGP systems without enabling the PCIe GART path.
- Command processor and rings:
  - `evergreen_cp_load_microcode()` uploads PFP/ME firmware.
  - `evergreen_cp_resume()` configures the graphics ring buffer and starts CP processing.
  - `evergreen_cp_start()` emits initialization packets, clear-state preamble data, and default graphics context state.
  - `evergreen_ring_ib_execute()` emits an indirect-buffer packet and optional next-read-pointer bookkeeping.
- Display and modesetting helpers:
  - `dce4_program_fmt()`, `dce4_wait_for_vblank()`, `evergreen_page_flip()`, `evergreen_page_flip_pending()`, and `evergreen_get_vblank_counter()` program display formatter, vblank waiting, page flips, and counters.
  - `evergreen_hpd_sense()`, `evergreen_hpd_set_polarity()`, `evergreen_hpd_init()`, and `evergreen_hpd_fini()` manage hotplug pins and polarity.
  - `evergreen_bandwidth_update()` coordinates line-buffer allocation and watermark programming using `struct evergreen_wm_params`.
- Reset and lockup:
  - `evergreen_gpu_check_soft_reset()` maps busy status bits to `RADEON_RESET_*` masks.
  - `evergreen_gpu_soft_reset()` halts engines, protects memory/display, applies GRBM/SRBM soft reset bits, and restores state.
  - `evergreen_gpu_pci_config_reset()` performs a harder PCI config reset path.
  - `evergreen_asic_reset()` chooses soft reset first and optionally hard reset.
  - `evergreen_gfx_is_lockup()` combines reset-mask detection with ring lockup testing.
- Interrupt handling:
  - `evergreen_disable_interrupt_state()`, `evergreen_irq_set()`, `evergreen_irq_ack()`, `evergreen_irq_suspend()`, `evergreen_get_ih_wptr()`, and `evergreen_irq_process()` configure, acknowledge, and process interrupt-handler ring entries.
- Power and thermal:
  - `evergreen_get_temp()` and `sumo_get_temp()` decode hardware temperature registers.
  - `sumo_pm_init_profile()`, `btc_pm_init_profile()`, `evergreen_pm_misc()`, `evergreen_pm_prepare()`, and `evergreen_pm_finish()` support profile-mode power-management transitions.
  - `evergreen_set_uvd_clocks()` and `sumo_set_uvd_clocks()` program UVD clocks by different hardware paths.
- RLC and UVD:
  - `sumo_rlc_init()` / `sumo_rlc_fini()` allocate and populate RLC save/restore and clear-state buffers.
  - `evergreen_rlc_resume()` loads RLC firmware and starts the RLC.
  - `evergreen_uvd_init()`, `evergreen_uvd_start()`, and `evergreen_uvd_resume()` initialize UVD resources, fences, ring, and firmware-controlled blocks.
- Important local data:
  - `crtc_offsets[6]` maps CRTC index to register offset.
  - Golden-register arrays and MCGC arrays encode chip-family tuning.
  - `sumo_rlc_save_restore_register_list[]` feeds RLC save/restore setup for IGP paths.
  - `struct evergreen_wm_params` collects display bandwidth and latency inputs.

## Control Flow

The normal initialization path starts in `evergreen_init()`. It reads and validates the BIOS, initializes ATOMBIOS, resets/posts the GPU as needed, applies golden registers, initializes scratch/surface/clock/fence infrastructure, initializes AGP if present, sizes and locates VRAM/GTT through `evergreen_mc_init()`, initializes buffer objects, loads firmware, initializes power management, sets up graphics/DMA/UVD/IH ring metadata, initializes the PCIe GART allocation, and finally calls `evergreen_startup()`.

`evergreen_startup()` performs the hardware bring-up sequence. It enables PCIe Gen2 and ASPM when applicable, initializes VRAM scratch, programs the memory controller, loads NI memory-controller firmware for DCE5 non-DPM cases, enables AGP or PCIe GART, initializes GPU graphics blocks, creates RLC buffers on IGP devices, initializes writeback, starts fence drivers, starts UVD, initializes KMS IRQ/IH handling, initializes graphics and DMA rings, uploads CP microcode, resumes CP and DMA execution, resumes UVD, initializes the IB pool, and initializes audio.

Memory-controller programming is guarded by `evergreen_mc_stop()` and `evergreen_mc_resume()`. The stop path disables VGA rendering, blanks or disables display fetches, waits for frame progress, handles DP SST blanking on DCE5, waits for MC idle, blocks CPU frame-buffer access, blackouts MC access, and locks double-buffered display registers. The resume path updates scanout base addresses, unblocks register updates, clears blackout, restores CPU frame-buffer access, reenables display fetches, and restores VGA access.

Graphics initialization in `evergreen_gpu_init()` is chip-family driven. It sets capabilities in `rdev->config.evergreen`, reads memory and fuse/register disable masks, computes tiling configuration and backend maps, writes address configuration registers for multiple blocks, configures queues, texture/shader/export/VGT/PA/CB/SQ resources, clears render targets and shader constant cache sizes, invalidates HDP cache state, and finalizes clipping/host path state.

Interrupt setup is split between state programming and IH ring processing. `evergreen_irq_set()` uses atomic interrupt enable flags in `rdev->irq` to program CP, DMA, vblank, page flip, HPD, thermal, and HDMI/AFMT interrupts. `evergreen_irq_process()` reads the IH write pointer, acknowledges display-side status registers, loops over 16-byte IH records, dispatches by `src_id`, processes fences for CP/DMA/UVD events, handles vblank/pageflip events, queues hotplug/DP/audio/thermal work, updates the IH read pointer, and restarts if new interrupts arrived while processing.

Reset flow starts with `evergreen_gpu_check_soft_reset()`, which reads GRBM/SRBM/DMA/VM/display status registers and builds a reset mask. `evergreen_asic_reset()` marks BIOS scratch as hung if needed, attempts `evergreen_gpu_soft_reset()`, rechecks status, and optionally performs `evergreen_gpu_pci_config_reset()` when a hard reset is enabled. The soft reset path halts CP/DMA, protects memory/display via MC stop, applies GRBM and SRBM reset bits, waits briefly, resumes MC/display state, and prints status before and after.

Display watermark flow begins in `evergreen_bandwidth_update()`. It counts active CRTCs, updates display priority, handles CRTCs in pairs sharing line buffers, calls `evergreen_line_buffer_adjust()` to allocate line-buffer partitions, and uses `evergreen_program_watermarks()` to calculate high- and low-clock latency watermarks. The calculations use fixed-point helpers and test whether average bandwidth, available bandwidth, and latency hiding are sufficient; if not, priority can be forced high.

## Dependencies

- Linux kernel facilities: PCI helpers, firmware loading, delays, spinlocks, atomics, workqueues, logging, endian conversion, and memory allocation.
- DRM core: encoder/connector/CRTC/framebuffer types, vblank handling, mode configuration lists, format metadata, and KMS interrupt helpers.
- Radeon driver internals:
  - Register definitions from `evergreen_reg.h`, `evergreend.h`, and related ASIC headers.
  - Core device state in `struct radeon_device`, `struct radeon_ring`, `struct radeon_ib`, `struct radeon_crtc`, `struct radeon_encoder`, and PM/MC/GART/RLC/UVD substructures.
  - Register macros such as `RREG32`, `WREG32`, `WREG32_P`, `RREG32_PCIE_PORT`, and indirect PIF/CG helpers.
  - Shared subsystems for ATOMBIOS, PM, BO/GEM, GART, fence, ring, IRQ, UVD, DMA, audio, and reset handling.
- Included local tables:
  - `evergreen_blit_shaders.h` provides `evergreen_default_state` and `evergreen_default_size` for CP clear-state setup.
  - `clearstate_evergreen.h` provides clear-state section data referenced by RLC setup.

## Integration Points

- ASIC callback layer: the functions in this file are used as Evergreen-family implementations for the broader Radeon ASIC operation table, including init/fini, suspend/resume, reset, ring IB execution, IRQ processing, MC programming, GART TLB flush, vblank/pageflip, PM hooks, temperature reads, and HPD handling.
- Firmware integration: CP PFP/ME firmware, RLC firmware, MC firmware for DCE5, and UVD firmware must already be loaded or loaded during initialization.
- Memory management: MC programming, GART table pinning, BO allocation, writeback buffer setup, and IB pool initialization must be ordered correctly so GPU rings and VM translation can operate.
- Display integration: DRM connectors/encoders/CRTCs provide mode and connector state used by formatter programming, hotplug setup, vblank/pageflip handling, line-buffer partitioning, and watermark programming.
- Power management: profile/DPM paths call into voltage, clock, display blanking, thermal interrupt, and watermark code; display state and clock state are coupled.
- Interrupt integration: IH events wake or schedule Radeon fence processing, KMS vblank handling, pageflip completion, hotplug work, DP work, audio work, and thermal work.

## Risks

- Register programming is highly order-sensitive. Reordering MC blackout, display blanking, ring setup, CP microcode upload, IRQ acknowledgement, or reset toggles can hang the GPU or display.
- Many paths are chip-family conditional. Mistaken family checks can apply wrong register tables, wrong SIMD/backend limits, wrong UVD clocking, or wrong RLC buffer formats.
- Timeout loops often warn but continue. MC idle, TLB flush, display frame progress, DMIF allocation, and PLL status failures can leave hardware partially configured.
- Interrupt acknowledgement order is explicitly important. Incorrect ack sequencing can lose vblank/pageflip/HPD/HDMI events or cause interrupt storms.
- The MC stop path contains display hacks for EFI and DP SST. Changes risk blank screens, broken resume, or display fetches during memory reprogramming.
- RLC buffer setup has multiple hardware-generation formats in one function. Size calculations and endian conversions must match firmware expectations.
- GART setup depends on a valid pinned table, dummy page, and correct VM context aperture. Bad addresses can trigger VM faults or memory corruption.
- Power-management changes interact with active CRTCs, voltage programming, display priority, and watermark calculations; low-clock watermarks that are too optimistic can underflow display scanout.

## Test and Build Signals

- Kernel build signal: this file should compile with the Radeon DRM driver enabled, with no missing symbols from the included Radeon ASIC headers and no type mismatches in firmware, ring, IRQ, PM, DRM, or PCI helper calls.
- Runtime initialization signals:
  - Successful `evergreen_init()` and `evergreen_startup()` should log GART enablement and avoid "startup failed", "failed to load firmware", "failed initializing CP/DMA/UVD fences", or "ring test" failures.
  - `evergreen_cp_resume()` should pass `radeon_ring_test()` for the graphics ring.
  - `r600_dma_resume()` and UVD resume should complete when those rings are enabled.
- Display signals:
  - Vblank counters should advance through `evergreen_get_vblank_counter()`.
  - Page flips should complete via pageflip IRQs or vblank handling.
  - Hotplug interrupts should queue hotplug or DP work without storms.
  - Watermark updates should not produce display underflow symptoms during multi-head or low-clock operation.
- Reset and fault signals:
  - `evergreen_gpu_check_soft_reset()` should return zero after successful reset/recovery.
  - VM fault logging in `evergreen_irq_process()` indicates address translation or command submission problems.
  - Repeated MC idle timeouts, IH overflow warnings, or GPU status registers stuck busy are important failure indicators.
