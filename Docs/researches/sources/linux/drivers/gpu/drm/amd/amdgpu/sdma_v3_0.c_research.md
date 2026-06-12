# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/sdma_v3_0.c

## Purpose

This file implements the AMDGPU SDMA 3.0/3.1 IP block for VI-era ASICs such as Tonga, Fiji, Carrizo, Stoney, Polaris, and Vegam. It owns SDMA firmware discovery, golden register programming, ring setup, command emission, VM page-table update packet emission, interrupt handling, reset handling, and clock-gating integration for the SDMA engine generation exposed as `sdma_v3_0_ip_block` and `sdma_v3_1_ip_block`.

The implementation supports one SDMA instance on Stoney and two instances on other covered ASICs. It focuses on the graphics SDMA rings; RLC compute SDMA queue stop/resume paths are present as TODO stubs.

## Important APIs and Data Structures

- `sdma_v3_0_ip_funcs`: the `amd_ip_funcs` lifecycle table used by the AMDGPU IP manager. It wires early/software/hardware init and fini, suspend/resume, idle waits, soft reset phases, clock-gating state, and power-gating state.
- `sdma_v3_0_ring_funcs`: the SDMA ring callback table. It provides read/write pointer accessors, IB emission, fence emission, VM flush, HDP flush, pipeline sync, tests, NOP insertion, IB padding, and SRBM register writes.
- `sdma_v3_0_vm_pte_funcs`: VM page table update callbacks for copy, write, and generated PTE/PDE packets.
- `sdma_v3_0_buffer_funcs`: TTM/memory-manager copy and fill callbacks using SDMA packet emission.
- `sdma_offsets`: maps logical SDMA instance indices to register offsets for SDMA0 and SDMA1.
- Golden register arrays such as `golden_settings_tonga_a11`, `golden_settings_fiji_a10`, `golden_settings_polaris10_a11`, `cz_golden_settings_a11`, and matching MGCG/CGCG arrays configure ASIC-specific defaults.
- IRQ source function tables `sdma_v3_0_trap_irq_funcs` and `sdma_v3_0_illegal_inst_irq_funcs` bind trap and illegal-instruction interrupt processing.

## Control Flow

Initialization begins in `sdma_v3_0_early_init()`, which chooses `adev->sdma.num_instances`, loads firmware with `sdma_v3_0_init_microcode()`, installs ring/buffer/VM-PTE/IRQ function tables, and returns control to the IP manager. `sdma_v3_0_sw_init()` registers SDMA trap and illegal-instruction IRQ IDs, configures per-instance rings for doorbells or SR-IOV poll-memory mode, names rings `sdma0` and `sdma1`, and initializes each ring with `amdgpu_ring_init()`.

Hardware init programs golden registers in `sdma_v3_0_hw_init()` and starts engines through `sdma_v3_0_start()`. Start disables context switching and halts engines, resumes graphics rings with `sdma_v3_0_gfx_resume()`, calls the RLC resume stub, then tests each ring. Graphics resume clears ring state, configures VM selection through SRBM, sets tiling and ring buffer registers, programs read/write pointer writeback, ring base, doorbell or poll-memory controls, enables ring buffer and IB processing, unhalts the MEs, and enables context switching.

Command submission uses the ring callback table. `sdma_v3_0_ring_emit_ib()` aligns the ring and emits an indirect-buffer packet with VMID. Fences write one or two 32-bit fence words and always emit a trap. Pipeline sync and HDP flush use SDMA polling packets. VM updates are emitted by copy/write/PTEPDE packet helpers that append directly into an `amdgpu_ib`.

Shutdown and suspend route through `sdma_v3_0_hw_fini()`, disabling context switching and halting SDMA. Soft reset is split into check/pre/post/reset phases: busy bits in `mmSRBM_STATUS2` populate `adev->sdma.srbm_soft_reset`, pre-reset disables SDMA, reset toggles `mmSRBM_SOFT_RESET`, and post-reset resumes affected rings.

## Dependencies

The file depends on AMDGPU core types and services from `amdgpu.h`, firmware helpers from `amdgpu_ucode.h`, tracing from `amdgpu_trace.h`, VI register access from `vi.h`/`vid.h`, packet definitions from `tonga_sdma_pkt_open.h`, and ASIC register headers for OSS, GMC, GCA, and BIF blocks. It relies heavily on AMDGPU helpers such as `amdgpu_ucode_request()`, `amdgpu_ring_init()`, `amdgpu_ring_test_helper()`, `amdgpu_ib_schedule()`, `amdgpu_gmc_emit_flush_gpu_tlb()`, `amdgpu_irq_add_id()`, and writeback allocation helpers.

## Integration Points

- Exported IP blocks `sdma_v3_0_ip_block` and `sdma_v3_1_ip_block` are consumed by ASIC discovery/static IP block tables.
- `adev->sdma.instance[i].ring.funcs` integrates with the scheduler, IB, fence, and reset paths.
- `adev->mman.buffer_funcs` and `adev->mman.buffer_funcs_ring` let TTM and memory management use SDMA for buffer copy/fill.
- `amdgpu_sdma_set_vm_pte_scheds()` connects SDMA packet emitters to VM page-table update scheduling.
- Trap IRQ processing calls `amdgpu_fence_process()` for queue 0 of each instance; illegal instructions report scheduler faults through `drm_sched_fault()`.
- Doorbell indices come from `adev->doorbell_index.sdma_engine[]`; SR-IOV virtual functions fall back to poll-memory write pointer handling.

## Risks

- RLC compute queue stop/resume support is explicitly unimplemented, so paths for compute SDMA queues are placeholders.
- Several big-endian paths carry comments about possible byte swapping, indicating portability risk outside the common little-endian path.
- Firmware names and feature-version assumptions are ASIC-specific; wrong `asic_type` mapping or missing firmware causes early init failure.
- The ring test depends on writeback memory and a tight microsecond polling loop, so engine stalls become init failures.
- The soft-reset path resumes rings but does not propagate errors from post-reset resume helpers.
- `sdma_v3_0_get_clockgating_state()` sets `*flags = 0` for SR-IOV but continues reading registers, which is harmless in normal flow only if callers tolerate it.

## Test and Build Signals

Build coverage comes from compiling this file with the AMDGPU driver and the referenced VI register/packet headers. Runtime smoke tests are built into `sdma_v3_0_ring_test_ring()` and `sdma_v3_0_ring_test_ib()`, both writing `0xDEADBEEF` through SDMA and validating writeback or fence completion. Hardware init also calls `amdgpu_ring_test_helper()` for each SDMA ring. Failure signals include firmware request errors, ring allocation failures, ring test timeouts, IB fence timeouts, and idle wait `-ETIMEDOUT`.
