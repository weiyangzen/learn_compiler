# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/gfx_v7_0.c

## Purpose

`gfx_v7_0.c` implements the AMDGPU GFX IP block for GFX7/CIK-family ASICs. It wires the block into the generic AMDGPU IP lifecycle, loads graphics and compute microcode, initializes GPU topology and register constants, creates graphics and compute rings, programs CP/MEC queues, manages RLC clear-state and power-gating support, handles GFX interrupts, and exposes ring/GFX/RLC operation tables used by the rest of the driver.

The file covers the GFX 7.1, 7.2, and 7.3 block descriptors at the bottom of the file. Those descriptors share the same `gfx_v7_0_ip_funcs` implementation and differ only in version metadata.

## Important APIs and Data Structures

- Firmware declarations use `MODULE_FIRMWARE()` for the required `pfp`, `me`, `ce`, `rlc`, and `mec` blobs for Bonaire, Hawaii, Kaveri, Kabini, and Mullins. Kaveri additionally requests `mec2`.
- `amdgpu_gds_reg_offset[]` maps each VMID to the GDS, GWS, and OA register addresses used by VMID initialization and GDS context switching.
- `spectre_rlc_save_restore_register_list[]` and `kalindi_rlc_save_restore_register_list[]` are RLC save/restore register scripts selected for APU variants.
- `gfx_v7_0_gfx_funcs` provides GPU-clock capture, SE/SH selection, wave dump helpers, ME/pipe/queue selection, and HDP flush mask calculation.
- `gfx_v7_0_rlc_funcs` provides RLC enable state, safe-mode controls, buffer sizing/filling for clear state, CP power-gating table sizing, resume/stop/reset/start, and SPM VMID update.
- `gfx_v7_0_ip_funcs` is the block-level integration table: `early_init`, `late_init`, `sw_init`, `sw_fini`, `hw_init`, `hw_fini`, suspend/resume, idle wait, soft reset, clockgating, and powergating.
- `gfx_v7_0_ring_funcs_gfx` and `gfx_v7_0_ring_funcs_compute` are the ring operation tables. They define packet alignment, NOP packet, pointer accessors, IB/fence/VM flush/GDS/HDP/memory-sync emitters, test hooks, and recovery hooks.
- `gfx_v7_1_ip_block`, `gfx_v7_2_ip_block`, and `gfx_v7_3_ip_block` are the exported IP block descriptors consumed by ASIC discovery code.
- `gfx_v7_0_mqd_commit()` is the file's non-static MQD programming entry point. The header declares it for external users that need to commit a `struct cik_mqd` to the selected HQD.

## Control Flow

Initialization starts in `gfx_v7_0_early_init()`, which sets one graphics ring, derives the compute ring count, installs the GFX/RLC function tables, and assigns ring/IRQ/GDS helpers. `gfx_v7_0_late_init()` then enables privileged register and instruction IRQ sources.

Software initialization in `gfx_v7_0_sw_init()` configures MEC topology, registers EOP and fault IRQ IDs, loads firmware through `gfx_v7_0_init_microcode()`, allocates RLC buffers through the RLC function table, allocates MEC HPD/EOP backing memory, initializes the graphics ring, initializes enabled compute rings across MEC queues, sets CE RAM size, and calls `gfx_v7_0_gpu_early_init()` to populate static topology and address-configuration fields.

Hardware initialization in `gfx_v7_0_hw_init()` programs constants with `gfx_v7_0_constants_init()`, fills the RLC clear-state buffer, resumes the RLC, then resumes the graphics and compute command processors through `gfx_v7_0_cp_resume()`. `gfx_v7_0_cp_resume()` disables GUI idle interrupts, loads CP microcode, programs and tests the graphics ring, programs and tests compute queues, then re-enables idle interrupts.

Graphics ring setup is split between `gfx_v7_0_cp_gfx_load_microcode()`, `gfx_v7_0_cp_gfx_resume()`, and `gfx_v7_0_cp_gfx_start()`. The resume path programs ring buffer registers and read-pointer writeback. The start path enables the CP, emits CE partition setup, clear-state preamble packets, cached raster configuration, and initial context packets.

Compute setup is split between `gfx_v7_0_cp_compute_load_microcode()`, `gfx_v7_0_mec_init()`, `gfx_v7_0_compute_pipe_init()`, `gfx_v7_0_compute_queue_init()`, and `gfx_v7_0_cp_compute_resume()`. Each compute queue gets a GTT MQD object, the target MEC/pipe/queue is selected through SRBM, the MQD is initialized, any active HQD is deactivated, and `gfx_v7_0_mqd_commit()` writes the MQD/HQD register range before MEC execution is enabled.

Tiling, raster, RB, CU, VMID, and GDS configuration happen inside `gfx_v7_0_constants_init()`. It initializes the tiling mode tables, detects active render backends, writes harvested raster configuration when needed, captures CU topology, initializes shader memory apertures for graphics and compute VMIDs, clears GDS/GWS/OA access for user VMIDs, and writes a long sequence of GFX default registers.

Runtime submission uses the ring function tables. GFX and compute rings share test helpers, VM flush emission, GDS switch emission, HDP flush emission, register writes, and soft recovery, but they differ in pointer handling, IB packet details, fence packets, and memory-sync packet type.

RLC and power management flow through `gfx_v7_0_rlc_init()`, `gfx_v7_0_rlc_resume()`, `gfx_v7_0_init_pg()`, `gfx_v7_0_fini_pg()`, `gfx_v7_0_set_clockgating_state()`, and `gfx_v7_0_set_powergating_state()`. The code loads RLC firmware, initializes clear-state/save-restore/CP-table buffers, handles RLC safe mode and SERDES waits, and toggles CGCG, MGCG, CP PG, GDS PG, static per-CU PG, dynamic per-CU PG, and GFX PG according to `cg_flags` and `pg_flags`.

Interrupt handling routes EOP events to `amdgpu_fence_process()` for the matching graphics or compute ring. Privileged register or instruction faults log an error and call `drm_sched_fault()` for the scheduler tied to the graphics ring or matching compute ring.

Teardown and reset reverse the setup: `gfx_v7_0_hw_fini()` drops IRQ references, disables CP, stops RLC, and disables PG; `gfx_v7_0_sw_fini()` finalizes rings and frees compute, RLC, MEC, clear-state, CP table, and firmware resources; `gfx_v7_0_soft_reset()` identifies busy GFX/CP/RLC/GRBM conditions, disables CG/PG, halts parsers, asserts GRBM/SRBM soft reset bits, then releases them.

## Dependencies

- Generic AMDGPU core types and helpers: `struct amdgpu_device`, `struct amdgpu_ip_block`, `struct amdgpu_ring`, `struct amdgpu_job`, `struct amdgpu_ib`, `struct amdgpu_irq_src`, firmware request/release helpers, ring allocation/commit/init/fini helpers, BO allocation/free helpers, RLC buffer helpers, GFX queue helpers, GDS helpers, and scheduler/fence helpers.
- CIK-specific register selection and structures: `cik_srbm_select()`, `struct cik_mqd`, register definitions, packet macros, field macros, and CIK flush constants.
- Firmware header layouts: `struct gfx_firmware_header_v1_0` and `struct rlc_firmware_header_v1_0`.
- Clear-state data from `clearstate_ci.h`, including `ci_cs_data`, `struct cs_section_def`, and `struct cs_extent_def`.
- Linux kernel facilities: firmware/module declarations, DMA fences, mutexes, delays, bit operations, endian helpers, and error codes.
- Hardware register access macros such as `RREG32`, `WREG32`, and `WDOORBELL32`; correctness depends on the caller having selected the right indexed register space when required.

## Integration Points

- The three exported `amdgpu_ip_block_version` objects register this implementation as the GFX block for GFX7 minor versions 1, 2, and 3.
- `gfx_v7_0_early_init()` installs function tables into `adev->gfx` and `adev->gfx.rlc`; later generic AMDGPU code calls through those tables rather than directly naming most local functions.
- Ring initialization exposes GFX and compute queues to the AMDGPU scheduler and fence machinery through `amdgpu_ring_init()`, EOP IRQ sources, and the ring function tables.
- Compute queue ownership and enabled-queue filtering use `amdgpu_gfx_compute_queue_acquire()` and `amdgpu_gfx_is_mec_queue_enabled()`, which connects this block to KFD/compute queue allocation policy.
- VM/TLB flushing delegates the low-level page-table invalidation packet sequence to `amdgpu_gmc_emit_flush_gpu_tlb()` and then emits GFX7-specific waits and synchronization packets.
- Fault interrupts integrate with DRM scheduler fault handling through `drm_sched_fault()`.
- RLC clear-state and CP-table allocation use shared AMDGPU RLC helpers, while this file supplies the GFX7 register lists, buffer sizes, and packet contents.
- GDS switching and VMID initialization use `adev->gds` state and `amdgpu_gds_reg_offset[]`, connecting ring submission to per-VMID GDS/GWS/OA partitioning.

## Risks

- Register programming order is critical. CP/RLC/CG/PG paths include delays, SERDES waits, safe-mode transitions, and explicit comments that ordering matters; changing order can cause hangs or incomplete power transitions.
- The tiling-mode tables are large ASIC-specific constants. A wrong entry can corrupt surface addressing or break userspace assumptions about tile mode indices.
- `gfx_v7_0_mqd_commit()` assumes the correct MEC/pipe/queue has already been selected through SRBM and writes a contiguous MQD/HQD register window based on `struct cik_mqd` layout. Any layout drift or wrong SRBM selection would program the wrong queue.
- Compute ring setup initializes all pipes' EOP backing space, but only queues owned/enabled by AMDGPU are exposed as rings. Interrupt enabling handles only MEC1 in `gfx_v7_0_set_compute_eop_interrupt_state()`, with comments noting other pipes are controlled by amdkfd.
- Several paths poll hardware with `adev->usec_timeout`; timeout behavior may vary with slow or wedged hardware and usually returns only `-ETIMEDOUT` without detailed recovery context.
- GFX and compute rings have different packet encodings for fences, IBs, and memory synchronization. Reusing the wrong emitter would silently produce invalid command streams.
- Power-gating and clock-gating are controlled by feature flags, but some register masks are literal constants. They are hard to audit without hardware documentation.
- `gfx_v7_0_is_rlc_enabled()` always returns true, so callers should not treat it as a hardware status read.
- Big-endian support is guarded in several places, and compute pointer accessors include comments questioning whether byte swapping is needed.

## Test and Build Signals

- Build coverage should compile this file with the AMDGPU DRM driver and all included GFX7/CIK register headers. Important exported symbols are the three `gfx_v7_*_ip_block` objects and `gfx_v7_0_mqd_commit()`.
- Firmware loading failures are explicit runtime signals: `gfx_v7_0_init_microcode()` logs a `gfx7: Failed to load firmware ...` error and releases any previously requested blobs.
- Ring liveness is checked by `gfx_v7_0_ring_test_ring()`, which writes `0xDEADBEEF` to `mmSCRATCH_REG0` through the ring, and by `gfx_v7_0_ring_test_ib()`, which schedules a small IB and waits on its fence.
- Hardware initialization returns errors from firmware loading, RLC buffer setup/resume, graphics ring setup, and compute queue setup. These return values are propagated through `sw_init()` and `hw_init()`.
- Idle and reset diagnostics come from `gfx_v7_0_wait_for_idle()` timeouts and `gfx_v7_0_soft_reset()` logging GRBM/SRBM reset values.
- Runtime interrupt behavior can be observed through EOP fence processing and fault logs: illegal register access and illegal instruction faults are reported and forwarded to the affected scheduler.
