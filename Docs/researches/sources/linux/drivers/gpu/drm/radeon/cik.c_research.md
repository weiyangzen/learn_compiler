# Research: sources/linux/drivers/gpu/drm/radeon/cik.c

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_e72b79eb0b0c_0001: lines 1-9020
- chunk_8315fb4340ad_0002: lines 9021-9807

## Synthesized Findings

### chunk_e72b79eb0b0c_0001 lines 1-9020

# Chunk Research: chunk_e72b79eb0b0c_0001

Source: `sources/linux/drivers/gpu/drm/radeon/cik.c`
Line range: 1-9020

## Scope

This chunk covers most of the Radeon CIK ASIC implementation: firmware declarations and loading, indirect register helpers, golden-register programming, memory-controller and GART setup, graphics/compute command processor bring-up, VM flushes, RLC clock/power gating, interrupt setup and processing, ASIC lifecycle entry points, and the start of DCE8 display formatter/watermark code. The chunk ends in the middle of `dce8_dmif_request_bandwidth()`, so the display watermark path is incomplete here.

## APIs and Entry Points

Externally visible CIK helpers in this range include:

- `cik_get_allowed_info_register()` gates user-visible info-ioctl register reads to a fixed set of status registers.
- `cik_didt_rreg()` / `cik_didt_wreg()` and `cik_pciep_rreg()` / `cik_pciep_wreg()` serialize indirect register access through `didt_idx_lock` and `pciep_idx_lock`.
- `ci_get_temp()` and `kv_get_temp()` read SMC thermal registers and return millidegrees Celsius.
- `cik_get_xclk()` derives the graphics reference clock from SPLL reference frequency and SMC clock-divider state.
- `cik_mm_rdoorbell()` / `cik_mm_wdoorbell()` access the MMIO doorbell aperture with bounds checks against `rdev->doorbell.num_doorbells`.
- `ci_mc_load_microcode()` uploads memory-controller firmware and IO debug registers for dGPU CIK chips.
- Ring and command submission callbacks: `cik_ring_test()`, `cik_fence_gfx_ring_emit()`, `cik_fence_compute_ring_emit()`, `cik_semaphore_ring_emit()`, `cik_copy_cpdma()`, `cik_ring_ib_execute()`, `cik_ib_test()`, `cik_gfx_get_rptr()`, `cik_gfx_get_wptr()`, `cik_gfx_set_wptr()`, `cik_compute_get_rptr()`, `cik_compute_get_wptr()`, and `cik_compute_set_wptr()`.
- Reset and lockup callbacks: `cik_gpu_check_soft_reset()`, `cik_asic_reset()`, and `cik_gfx_is_lockup()`.
- VM/GART callbacks: `cik_pcie_gart_tlb_flush()`, `cik_ib_parse()`, `cik_vm_init()`, `cik_vm_fini()`, and `cik_vm_flush()`.
- RLC/CG/PG helpers exported to sibling code: `cik_enter_rlc_safe_mode()`, `cik_exit_rlc_safe_mode()`, `cik_update_cg()`, `cik_init_cp_pg_table()`, `cik_get_csb_size()`, and `cik_get_csb_buffer()`.
- Interrupt and lifecycle callbacks: `cik_irq_set()`, `cik_irq_process()`, `cik_resume()`, `cik_suspend()`, `cik_init()`, and `cik_fini()`.
- Display entry point `dce8_program_fmt()` plus local DCE8 line-buffer and bandwidth helpers through the start of `dce8_dmif_request_bandwidth()`.

Major static helpers include `cik_init_microcode()`, `cik_init_golden_registers()`, `cik_tiling_mode_table_init()`, `cik_gpu_init()`, `cik_cp_*()` graphics/compute command-processor helpers, `cik_mec_init()` / `cik_mec_fini()`, `cik_gpu_soft_reset()`, `cik_gpu_pci_config_reset()`, `cik_mc_program()`, `cik_mc_init()`, `cik_pcie_gart_enable()` / disable / fini, `cik_rlc_resume()`, `cik_init_cg()` / fini, `cik_init_pg()` / fini, `cik_irq_init()` / disable / suspend / fini / ack, `cik_uvd_*()`, `cik_vce_*()`, and `cik_startup()`.

## Control Flow

The primary initialization path is `cik_init()`. It reads and validates ATOM BIOS, posts the GPU if needed, programs family-specific golden registers, initializes scratch/surface/clocks/fences, queries memory-controller parameters, initializes the BO manager, loads firmware if absent, initializes power management, creates ring descriptors and doorbells, initializes UVD/VCE and the interrupt ring, prepares the PCIe GART, then calls `cik_startup()`.

`cik_startup()` is the main hardware bring-up sequence. It enables PCIe gen3 and ASPM through helpers defined after this chunk, creates the VRAM scratch page, programs MC apertures, optionally loads MC firmware, enables the PCIe GART, initializes GPU tiling/RB/3D state, allocates RLC buffers, initializes writeback and MEC resources, starts fence drivers for GFX/compute/SDMA rings, starts UVD/VCE, initializes and enables the interrupt handler, initializes ring buffers, resumes the graphics and compute CPs, resumes SDMA through `cik_sdma_resume()` in another file, resumes UVD/VCE rings, initializes IB and VM managers, then starts audio.

Suspend and teardown reverse most of that state. `cik_suspend()` stops PM/audio/VM, disables CP and SDMA, suspends UVD/VCE, disables PG/CG, suspends IRQ/RLC, disables writeback and GART. `cik_fini()` fully tears down PM, CP, SDMA, PG/CG, IRQ, RLC, MEC, writeback, VM/IB/IRQ KMS, UVD/VCE, GART, scratch, GEM, fences, BOs, ATOMBIOS, and BIOS memory.

The command processor path is split into graphics and compute. Graphics firmware loading writes PFP, CE, and ME microcode; `cik_cp_gfx_resume()` programs CP ring base, size, read/write pointers, writeback address, starts the ring with clear-state packets from `cik_default_state`, then tests it. Compute firmware loading writes MEC1 and, for Kaveri, MEC2. `cik_mec_init()` allocates HPD/EOP memory; `cik_cp_compute_resume()` initializes per-pipe HPD EOP registers and two kernel queues backed by MQD BOs, programs HQD registers under `srbm_mutex`, enables doorbells, activates queues, and ring-tests them.

The reset flow begins with `cik_gpu_check_soft_reset()`, which samples GRBM/SRBM/SDMA/status registers and returns a reset mask. `cik_asic_reset()` optionally takes a hard PCI config reset immediately, otherwise marks BIOS scratch as engine-hung, performs `cik_gpu_soft_reset()`, rechecks, and may fall back to PCI config reset if `radeon_hard_reset` is enabled. Soft reset disables PG/CG, stops RLC, halts CP/MEC/SDMA, stops MC, writes GRBM/SRBM soft-reset bits, resumes MC, and logs status registers.

The interrupt path uses an IH ring. `cik_irq_init()` allocates it, initializes RLC, programs IH base/control/writeback, disables all sources, enables bus mastering, and turns interrupts on. `cik_irq_set()` materializes software state from `rdev->irq` atomics and arrays into CP, SDMA, CRTC, pflip, and HPD interrupt masks. `cik_irq_process()` acknowledges display status, walks 16-byte IH vectors, dispatches vblank/vline/page-flip/HPD/UVD/VCE/CP/SDMA/thermal/VM-fault events, processes fences, queues hotplug/DP/thermal work, and requests GPU reset on illegal command-stream events.

## State and Data

This chunk defines large static register tables:

- Firmware names via `MODULE_FIRMWARE()` for Bonaire, Hawaii, Kaveri, Kabini, and Mullins, in both legacy uppercase and newer lowercase firmware layouts.
- RLC save/restore register lists for Spectre/Kaveri and Kalindi/Kabini/Mullins.
- Family-specific golden and MGCG/CGCG register sequences for Bonaire, Spectre/Kaveri, Kalindi/Kabini, Hawaii, and Godavari/Mullins.
- Legacy IO MC register tables for Bonaire and Hawaii.

Important mutated `rdev` state includes:

- `rdev->new_fw` and firmware pointers (`pfp_fw`, `me_fw`, `ce_fw`, `mec_fw`, `mec2_fw`, `rlc_fw`, `sdma_fw`, `mc_fw`, `smc_fw`) from `cik_init_microcode()`.
- `rdev->config.cik` geometry, tiling, active CU count, backend mask, tile/macro-tile arrays, and FIFO sizing from `cik_gpu_init()` and tiling/RB helpers.
- `rdev->mc` aperture, VRAM size/width, visible VRAM, GTT placement, and VRAM scratch programming from `cik_mc_init()` and `cik_mc_program()`.
- `rdev->ring[]` descriptors for GFX, CP1, CP2, SDMA0, SDMA1, UVD, and VCE, including ring sizes, read/write pointer offsets, MEC identifiers, queues, doorbells, MQD BOs, and readiness flags.
- `rdev->mec` pipe/queue counts and HPD/EOP BO/GPU address.
- `rdev->rlc` register-list pointers, clear-state data, CP jump-table buffer, save/restore buffer, and PG/CG programming.
- `rdev->gart`, `rdev->vm_manager`, and VM context page-table base state.
- `rdev->ih` ring state, `rdev->irq.stat_regs.cik`, `rdev->pm` vblank/thermal state, and `rdev->needs_reset`.

The chunk also defines `struct hqd_registers`, `struct bonaire_mqd`, `struct kv_reset_save_regs`, and `struct dce8_wm_params` as local hardware-layout or calculation data structures.

## Dependencies

The code depends heavily on Radeon core helpers and hardware macros from included headers: `radeon.h`, `radeon_asic.h`, `cik.h`, `cikd.h`, `evergreen.h`, `si.h`, `vce.h`, `radeon_audio.h`, `radeon_ucode.h`, `clearstate_ci.h`, and `cik_blit_shaders.h`.

Cross-file dependencies visible in this chunk include:

- SDMA implementation from `sources/linux/drivers/gpu/drm/radeon/cik_sdma.c` via `cik_sdma_resume()`, `cik_sdma_enable()`, and `cik_sdma_fini()`.
- UVD/VCE lower-level helpers such as `radeon_uvd_*()`, `uvd_v1_0_*()`, `uvd_v4_2_resume()`, `radeon_vce_*()`, `vce_v1_0_init()`, and `vce_v2_0_resume()` / `vce_v2_0_enable_mgcg()`.
- Evergreen/SI shared helpers for memory-controller stop/resume, display-hung detection, VGA render disable, VRAM/GTT placement, UVD internal clock gating, and RLC reset.
- Radeon memory, fence, IB, VM, IRQ, PM, audio, BIOS, BO, GEM, doorbell, writeback, scratch, and ring infrastructure.
- Linux kernel firmware, PCI, DRM vblank, workqueue, atomics, spinlock, mutex, endian, fixed-point, and delay APIs.

## Risks and Edge Cases

- Firmware loading intentionally rejects mixed old/new firmware sets. A partial new-firmware load sets `new_fw` count but fails if not all required images are validated; error cleanup releases all firmware pointers.
- Several firmware size checks only apply to legacy blobs. New firmware trusts validated headers and offsets, so malformed but validator-passing metadata would affect microcode upload ranges.
- `ci_mc_load_microcode()` returns success even if MC training loops time out; it does not convert a missing `TRAIN_DONE_D0/D1` into an error.
- Doorbell MMIO helpers log out-of-range access and drop/return zero, but callers must still handle silent non-delivery for compute queues.
- Register sequencing is highly order-sensitive: PG/CG disable precedes reset; MC is stopped before aperture/reset changes; SRBM selection is protected by `srbm_mutex`; indirect DIDT/PCIEP accesses use spinlocks.
- `cik_cp_compute_resume()` tests both compute rings but returns 0 even if an individual ring test fails after marking that ring not ready.
- The CP interrupt selection logic maps pipe `3` to `cp_m1p2`/`cp_m2p2`, matching the source but suspicious because pipe-specific registers for pipe 3 exist and are otherwise named `cp_m1p3`/`cp_m2p3`.
- `cik_irq_process()` uses bitwise `&` rather than logical `&&` in CP EOP ring matching; this is probably harmless for boolean comparisons but is easy to misread.
- Reset paths include comments for incomplete engine coverage and compute handling. Illegal CP/SDMA commands set a broad reset request rather than a narrow per-engine recovery.
- Display line-buffer allocation assumes modes above 4096 pixels are too large for one controller but still programs a fallback allocation; combined-controller handling is outside this chunk.
- The chunk ends mid-function at `dce8_dmif_request_bandwidth()`, so display watermark correctness cannot be evaluated from this chunk alone.

## Unresolved Cross-Chunk References

- `cik_pcie_gen3_enable()` and `cik_program_aspm()` are declared and called by `cik_startup()` but defined after this chunk.
- The remainder of `dce8_dmif_request_bandwidth()` and the rest of DCE8 bandwidth/watermark programming continue after line 9020.
- UVD/VCE clock programming (`cik_set_uvd_clocks()`, `cik_set_vce_clocks()`) is outside this chunk.
- ASIC callback table wiring that points external Radeon operations at these functions is not in this chunk and must be checked elsewhere.
- SDMA ring implementation and VM page-table update helpers live in `cik_sdma.c`; this chunk only coordinates SDMA lifecycle and interrupt/fence handling.
- The definitions and exact semantics of many hardware bit macros are in `cikd.h` and related headers, not in this chunk.


### chunk_8315fb4340ad_0002 lines 9021-9807

# Chunk Research: chunk_8315fb4340ad_0002

Source path: `sources/linux/drivers/gpu/drm/radeon/cik.c`
Line range: 9021-9807

## Scope

This chunk covers the tail of the CIK/DCE8 display watermark implementation, exported ASIC hooks for display bandwidth updates, GPU clock counter snapshots, UVD/VCE clock programming helpers, PCIe gen2/gen3 link-speed enablement, and CIK ASPM programming.

The range begins inside the comment for `dce8_dmif_request_bandwidth()` and ends at the closing brace of `cik_program_aspm()`. It depends on the preceding chunk for the `struct dce8_wm_params` definition and for the raw DRAM/data-return bandwidth helpers, and it depends on earlier/later file initialization paths for when these helpers are called.

## APIs And Entry Points

- `dce8_dmif_request_bandwidth(struct dce8_wm_params *wm)` is a static helper that estimates DMIF request bandwidth from display clock, 32 bytes per request unit, and a hard-coded 0.8 efficiency.
- `dce8_available_bandwidth(struct dce8_wm_params *wm)` returns the minimum of raw DRAM bandwidth, data-return bandwidth, and DMIF request bandwidth.
- `dce8_average_bandwidth(struct dce8_wm_params *wm)` computes average scanout bandwidth from source width, bytes per pixel, vertical scale ratio, and line time.
- `dce8_latency_watermark(struct dce8_wm_params *wm)` computes a latency watermark in ns, including memory-controller latency, chunk/cursor return time, display-controller latency, other active heads, line-buffer fill bandwidth, and vertical scaling/tap/interlace cases.
- `dce8_average_bandwidth_vs_dram_bandwidth_for_display()`, `dce8_average_bandwidth_vs_available_bandwidth()`, and `dce8_check_latency_hiding()` are boolean fit checks used by watermark programming.
- `dce8_program_watermarks(struct radeon_device *rdev, struct radeon_crtc *radeon_crtc, u32 lb_size, u32 num_heads)` calculates high-clock and low-clock watermarks for one CRTC and writes DPG latency watermark registers.
- `dce8_bandwidth_update(struct radeon_device *rdev)` is exported through the CIK display ASIC hook table. It counts enabled CRTCs, adjusts each line buffer, and programs watermarks for each CRTC.
- `cik_get_gpu_clock_counter(struct radeon_device *rdev)` is exported through the CIK ASIC hook table. It captures and returns the 64-bit RLC GPU clock counter under `gpu_clock_mutex`.
- `cik_set_uvd_clocks(struct radeon_device *rdev, u32 vclk, u32 dclk)` is exported through the UVD hook table and programs VCLK then DCLK via `cik_set_uvd_clock()`.
- `cik_set_vce_clocks(struct radeon_device *rdev, u32 evclk, u32 ecclk)` is exported through the VCE hook table and programs ECLK from the `ecclk` argument. The visible `evclk` parameter is not used in this implementation.
- `cik_pcie_gen3_enable(struct radeon_device *rdev)` is a static startup helper that enables PCIe gen2/gen3 link speeds when supported and allowed by module policy.
- `cik_program_aspm(struct radeon_device *rdev)` is a static startup helper that programs CIK PCIe ASPM/L0s/L1 and related SMC clock source settings.

## Control Flow

Display bandwidth update starts at `dce8_bandwidth_update()`. It returns immediately if KMS mode configuration is not initialized, updates display priority, counts enabled CRTCs, then iterates over all CRTCs. For each CRTC it obtains the mode, calls `dce8_line_buffer_adjust()`, and calls `dce8_program_watermarks()`.

`dce8_program_watermarks()` only performs detailed calculations when the CRTC is enabled, at least one head is active, and a mode pointer is present. It derives active and total line time from mode timing and pixel clock, clamps line time to 65535, then builds two `dce8_wm_params` structs: one for high clocks and one for low clocks. Under DPM it queries high/low mclk and sclk with `radeon_dpm_get_mclk()` and `radeon_dpm_get_sclk()`; otherwise it uses current clocks. Both paths populate display clock, source width, active/blank time, interlace flag, vertical scale ratio, scaler tap estimate, fixed 4-byte pixel size, line-buffer size, DRAM channel count, and active head count.

Each watermark path calls `dce8_latency_watermark()` and clamps the result to 65535. The fit-check helpers may emit a debug message saying priority should be forced high, but this chunk does not actually change priority in response. The function then selects watermark set A, writes `DPG_PIPE_LATENCY_CONTROL`, selects set B, writes it again, restores the original mask selection, and caches `line_time`, `wm_high`, and `wm_low` in `struct radeon_crtc` for later DPM use.

`dce8_latency_watermark()` computes available bandwidth first, then derives chunk return time, cursor return time, DC latency, aggregate other-head return time, and base latency. It chooses two or four max source lines per destination line based on vertical scaling, scaler taps, and interlace. It divides available bandwidth across heads, limits line-buffer fill bandwidth by DMIF and display-clock/pixel-size rates, converts the fill requirement to time, and adds any excess over active scanout time to the base latency.

Clock programming is synchronous and polling-based. `cik_set_uvd_clocks()` programs VCLK first and aborts on error before programming DCLK. `cik_set_uvd_clock()` asks AtomBIOS for dividers, updates the target SMC clock control register, then polls the supplied status register up to 100 times with 10 ms delays for `DCLK_STATUS`. `cik_set_vce_clocks()` similarly computes dividers, waits for `ECLK_STATUS`, writes `CG_ECLK_CNTL`, then waits for `ECLK_STATUS` again.

PCIe startup flow in this chunk is invoked from `cik_startup()` before memory-controller/GART/GPU initialization. `cik_pcie_gen3_enable()` exits for root-bus devices, disabled `radeon.pcie_gen2`, IGPs, non-PCIe devices, unknown/unsupported root-port speed, or non-PCIe endpoints. For gen3 it may retry equalization: it disables hardware autonomous width, renegotiates link width if current width is below detected width, loops up to ten times saving link-control state, quiescing the link, requesting redo equalization, sleeping 100 ms, restoring selected link-control bits, and clearing quiesce. It then forces software speed changes, writes the endpoint target link speed, initiates the speed change, and polls up to `rdev->usec_timeout` microseconds for completion.

`cik_program_aspm()` exits for disabled `radeon_aspm`, IGPs, or non-PCIe devices. It programs N_FTS override, forces recovery behavior, ignores EDB errors, sets L0s/L1 inactivity timers, optionally enables PLL power-off in L1, configures dynamic lane power state, checks root-port CLKPM support, and if present enables deeper PCIe/SMC clock powerdown sources. It finally enables PCIe memory light-sleep bits and may disable L0s inactivity if reverse transmit/receive bits and an all-ones N_FTS condition are observed.

## State And Data Effects

- Display register writes target `DPG_WATERMARK_MASK_CONTROL` and `DPG_PIPE_LATENCY_CONTROL` at each CRTC's `crtc_offset`.
- Per-CRTC cached state updated by this chunk includes `lb_vblank_lead_lines`, `line_time`, `wm_high`, and `wm_low`.
- Watermark calculations read mode timing fields, CRTC enabled state, `radeon_crtc->vsc`, `radeon_crtc->rmx_type`, DPM enablement, current/DPM sclk and mclk values, display priority, and DRAM channel count.
- `cik_get_gpu_clock_counter()` writes `RLC_CAPTURE_GPU_CLOCK_COUNT`, then reads `RLC_GPU_CLOCK_COUNT_LSB` and `RLC_GPU_CLOCK_COUNT_MSB`; serialization is via `rdev->gpu_clock_mutex`.
- UVD/VCE clock functions write SMC clock control registers including `CG_VCLK_CNTL`, `CG_DCLK_CNTL`, and `CG_ECLK_CNTL`; they poll SMC status registers and return `-ETIMEDOUT` if status never appears.
- PCIe speed programming reads and writes CIK PCIe port registers through `RREG32_PCIE_PORT()`/`WREG32_PCIE_PORT()` and endpoint/root PCIe capability registers through Linux PCIe helpers.
- ASPM programming mutates PCIe link control, PIF powerdown, lane power, PCIe memory light-sleep, and SMC clock source registers. These are hardware side effects with no rollback path in this chunk.

## Dependencies

- The watermark helpers depend on `struct dce8_wm_params`, `dce8_dram_bandwidth()`, `dce8_dram_bandwidth_for_display()`, `dce8_data_return_bandwidth()`, `dce8_line_buffer_adjust()`, and `cik_get_number_of_dram_channels()` from nearby earlier lines in `cik.c`.
- Fixed-point arithmetic depends on `fixed20_12` and helpers/macros such as `dfixed_const()`, `dfixed_div()`, `dfixed_mul()`, and `dfixed_trunc()`.
- Display state depends on DRM mode structures, Radeon mode structures, `DRM_MODE_FLAG_INTERLACE`, `RMX_OFF`, `DIV_ROUND_UP`, `min()`, and CRTC register field macros such as `LATENCY_WATERMARK_MASK()`, `LATENCY_LOW_WATERMARK()`, and `LATENCY_HIGH_WATERMARK()`.
- Power-management and clock paths depend on `rdev->pm`, `PM_METHOD_DPM`, `radeon_dpm_get_mclk()`, `radeon_dpm_get_sclk()`, `radeon_atom_get_clock_dividers()`, `struct atom_clock_dividers`, and SMC register access macros from `radeon.h`.
- Public hook wiring is outside this chunk: `radeon_asic.c` assigns `dce8_bandwidth_update`, `cik_get_gpu_clock_counter`, `cik_set_uvd_clocks`, and `cik_set_vce_clocks` into the CIK/Kaveri/Mullins ASIC tables; `radeon_asic.h` declares their prototypes.
- PCIe/ASPM code depends on Linux PCI core helpers (`pci_is_root_bus()`, `pci_is_pcie()`, `pcie_get_speed_cap()`, `pcie_capability_*()`), module parameters `radeon_pcie_gen2` and `radeon_aspm`, `rdev->pdev`, `rdev->flags`, `RADEON_IS_IGP`, `RADEON_IS_PCIE`, and `rdev->usec_timeout`.
- The static prototypes for `cik_pcie_gen3_enable()` and `cik_program_aspm()` are near the top of the file; their visible caller is `cik_startup()` in an earlier chunk.

## Risks And Invariants

- Several watermark divisions assume nonzero timing and bandwidth inputs. `dce8_latency_watermark()` divides by `available_bandwidth` and `wm->disp_clk` before checking `wm->num_heads == 0`; current callers avoid zero heads for the detailed path, but zero clocks or zero available bandwidth would still be unsafe.
- `dce8_average_bandwidth_vs_*()` divide by `wm->num_heads` with no internal guard. They are only safe under the caller's nonzero active-head condition.
- `dce8_check_latency_hiding()` divides `wm->lb_size` by `wm->src_width`; it relies on valid mode widths from KMS.
- Watermark pixel size is hard-coded to 4 bytes per pixel with an `XXX` comment. Formats with different bytes per pixel may get conservative or inaccurate watermarks.
- The "force priority to high" branches only log a debug message in this chunk. Any actual priority enforcement, if intended, must happen elsewhere.
- Watermark programming writes registers even for disabled CRTCs after the detailed calculation block, using zero/default `line_time` and watermark values. This appears intentional for clearing or programming inactive pipes but depends on hardware accepting those values.
- `cik_set_vce_clocks()` ignores `evclk`; callers expecting separate EVCLK/ECCLK programming cannot infer that from this function alone.
- Poll loops in UVD/VCE clock programming can block for about one second per status wait (`100 * 10 ms`). PCIe gen3 equalization can sleep for up to about one second before the final microsecond poll.
- `cik_pcie_gen3_enable()` reads `rdev->pdev->bus->self` into `root` before the root-bus early return. The value is not dereferenced before the return, but the assignment relies on normal PCI bus layout assumptions.
- PCIe link training and ASPM writes are platform-sensitive. Incorrect capability detection, firmware quirks, or register definitions can affect link stability, link width, power management, or resume behavior.
- ASPM local booleans are hard-coded false, so this chunk has no runtime quirk table to disable L0s, L1, PLL-off-in-L1, or CLKREQ programming for problematic systems.

## Unresolved Cross-Chunk References

- The exact definitions and legal ranges for `dce8_wm_params` inputs, fixed-point scaling, and preceding bandwidth helpers are outside this chunk, although the nearby earlier lines show their structure and formulas.
- The line-buffer allocation policy in `dce8_line_buffer_adjust()` is outside this chunk and determines `lb_size`, which heavily affects latency hiding and vblank lead lines.
- `cik_startup()` calls `cik_pcie_gen3_enable()` and `cik_program_aspm()`, but the surrounding initialization ordering, error handling, suspend/resume behavior, and teardown are outside this range.
- The DPM consumers of `radeon_crtc->wm_high`, `wm_low`, and `line_time` are outside this chunk; this report cannot verify how saved watermarks are later sent to the SMC.
- Register field macro definitions for DPG, RLC, SMC, and PCIe registers are in headers such as `cikd.h` and `radeon.h`, not in this chunk.
- Hardware reset values and board/ASIC-specific quirks for PCIe speed changes and ASPM are not visible here.

