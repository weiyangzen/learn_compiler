# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/gfx_v6_0.c

## Purpose

`gfx_v6_0.c` implements the AMDGPU GFX IP block for Southern Islands-era GFX 6.0 ASICs: Tahiti, Pitcairn, Verde, Oland, and Hainan. It wires the GFX block into the AMDGPU IP-block lifecycle, loads PFP/ME/CE/RLC firmware, initializes GPU geometry and tiling configuration, brings up one graphics command ring plus up to two compute rings, manages RLC-assisted clear-state and power/clock gating, and handles GFX end-of-pipe and command-stream fault interrupts.

The file is hardware-facing driver code. Most of its behavior is expressed through MMIO register reads/writes, packet emission into AMDGPU rings, and callbacks exposed through `amd_ip_funcs`, `amdgpu_ring_funcs`, `amdgpu_gfx_funcs`, `amdgpu_rlc_funcs`, and `amdgpu_irq_src_funcs`.

## Important APIs and data structures

- Firmware declarations name required blobs for each supported ASIC family: `*_pfp.bin`, `*_me.bin`, `*_ce.bin`, and `*_rlc.bin` under `amdgpu/`.
- `GFX6_NUM_GFX_RINGS` is one graphics ring; `GFX6_NUM_COMPUTE_RINGS` is two compute rings, capped by `amdgpu_gfx_get_num_kcq()`.
- `gfx_v6_0_ip_block` is the exported IP-block descriptor with type `AMD_IP_BLOCK_TYPE_GFX`, version `6.0.0`, and `gfx_v6_0_ip_funcs`.
- `gfx_v6_0_ip_funcs` provides lifecycle and power hooks: early init, software init/fini, hardware init/fini, suspend/resume, idle polling, clockgating, and powergating.
- `gfx_v6_0_ring_funcs_gfx` and `gfx_v6_0_ring_funcs_compute` define packet emission, pointer access, fence emission, VM flush, pipeline sync, IB submission, ring tests, and memory sync for graphics and compute rings.
- `gfx_v6_0_gfx_funcs` exposes GFX helper callbacks for GPU clock reads, SE/SH selection, wave data/SGPR reads, and ME/pipe/queue selection. `select_me_pipe_q` is explicitly not implemented and logs that state.
- `gfx_v6_0_rlc_funcs` exposes RLC init/resume/stop/reset/start callbacks.
- `gfx_v6_0_eop_irq_funcs`, `gfx_v6_0_priv_reg_irq_funcs`, and `gfx_v6_0_priv_inst_irq_funcs` connect interrupt enable/disable and processing callbacks to AMDGPU IRQ sources.
- `verde_rlc_save_restore_register_list` and `si_cs_data` are used to build RLC save/restore and clear-state buffers. The register list is local to this file; `si_cs_data` comes from the included clear-state data.
- ASIC-specific constants populate `adev->gfx.config`, including shader engines, tile pipes, CUs, shader arrays, render backends, texture channel caches, FIFO sizes, GPRS, GS threads, hardware contexts, and `gb_addr_config`.

## Control flow

Early setup starts in `gfx_v6_0_early_init()`. It sets `xcc_mask`, ring counts, GFX/RLC callback tables, ring function tables, and IRQ function tables. No firmware or buffers are allocated at this stage.

Software initialization is handled by `gfx_v6_0_sw_init()`. It registers legacy IRQ IDs 181, 184, and 185 for EOP, privileged-register faults, and privileged-instruction faults. It then calls `gfx_v6_0_init_microcode()` to choose the ASIC firmware prefix and request PFP, ME, CE, and RLC firmware. After firmware loading, it initializes RLC BO state via `adev->gfx.rlc.funcs->init()`, creates the single graphics ring with 2048 dwords, creates up to two compute rings with 1024 dwords each, and records supported reset masks.

Hardware initialization is handled by `gfx_v6_0_hw_init()`. It calls `gfx_v6_0_constants_init()` to program ASIC-specific geometry, address configuration, tiling tables, render backend state, TCC steering, SPI state, CU information, CP queue thresholds, FIFO sizing, cache invalidation defaults, and related fixed registers. It then resumes RLC, resumes the command processor, and sets `adev->gfx.ce_ram_size`.

Command processor resume is layered. `gfx_v6_0_cp_resume()` disables GUI idle interrupts, loads PFP/CE/ME microcode through `gfx_v6_0_cp_load_microcode()`, initializes and tests the graphics ring through `gfx_v6_0_cp_gfx_resume()`, initializes and tests compute rings through `gfx_v6_0_cp_compute_resume()`, and finally reenables GUI idle interrupts.

Graphics ring bring-up writes CP ring-buffer control registers, resets ring pointers, programs the read-pointer writeback address and ring base, starts the CP with `gfx_v6_0_cp_gfx_start()`, and runs `amdgpu_ring_test_helper()`. `gfx_v6_0_cp_gfx_start()` emits initialization packets, CE partition base setup, clear-state preamble packets derived from RLC clear-state data, a clear-state packet, and context register defaults before committing the ring.

Compute ring bring-up separately programs CP_RB1 and CP_RB2 control, write pointer, read-pointer writeback address, and base registers, then tests each initialized compute ring. GFX6 compute rings do not use doorbells in this implementation.

RLC setup begins in `gfx_v6_0_rlc_init()`, which installs the save/restore register list, assigns clear-state data, allocates RLC save/restore state through common AMDGPU helpers, allocates a reserved clear-state BO, writes clear-state metadata, fills the clear-state command buffer with `gfx_v6_0_get_csb_buffer()`, then unmaps/unreserves the BO. `gfx_v6_0_rlc_resume()` stops and resets RLC, initializes power/clock-gating state, zeros RLC run-list/load-balance registers, uploads RLC firmware, optionally enables load-balance per-watt for DDR3, and starts RLC.

Runtime packet emission flows through ring callbacks. Fence emission performs cache flush/sync packets and emits `PACKET3_EVENT_WRITE_EOP`. IB emission chooses normal or constant-engine IB packets, applies the job VMID, and optionally emits `SWITCH_BUFFER` for context switches. VM flush delegates TLB flush packet generation to `amdgpu_gmc_emit_flush_gpu_tlb()` and waits for invalidation completion. Pipeline sync waits on the ring fence sync address and inserts extra GFX-only CE/ME synchronization.

Interrupt handling maps EOP interrupts by `entry->ring_id`: ring 0 signals the graphics ring; ring IDs 1 and 2 signal compute rings 0 and 1. Privileged register and privileged instruction interrupts log command-stream errors and call `drm_sched_fault()` on the ring scheduler selected from the same ring ID mapping.

Shutdown paths are short. `gfx_v6_0_hw_fini()` disables CP, stops RLC, and finalizes power-gating state. `gfx_v6_0_suspend()` delegates to hardware fini; `gfx_v6_0_resume()` delegates to hardware init. `gfx_v6_0_sw_fini()` tears down graphics/compute rings and finalizes RLC allocations.

## Dependencies

This file depends on AMDGPU core types and helpers from `amdgpu.h`, `amdgpu_ih.h`, `amdgpu_gfx.h`, and `amdgpu_ucode.h`. It uses common ring, IB, IRQ, BO, firmware, reset-mask, fence, scheduler-fault, and GFX RLC helper APIs from the driver core.

It depends on SI/GFX6 hardware register definitions and masks from `si.h`, `sid.h`, `si_enums.h`, and generated register headers under `bif/`, `oss/`, `gca/`, `gmc/`, and `dce/`. Register access is via the AMDGPU `RREG32`, `WREG32`, `WREG32_FIELD`, `REG_GET_FIELD`, and `REG_SET_FIELD` conventions.

It depends on firmware headers `gfx_firmware_header_v1_0` and `rlc_firmware_header_v1_0` to parse microcode versions, feature versions, sizes, and offsets. It also depends on `clearstate_si.h` for SI clear-state data used by RLC and CP initialization.

Kernel dependencies include firmware loading, module firmware metadata, DMA fence waiting, memory allocation through GEM/BO helpers, mutexes, delay helpers, warnings, and DRM logging/scheduler APIs.

## Integration points

The exported `gfx_v6_0_ip_block` is the main integration point for ASIC discovery and IP-block registration. Once selected by the AMDGPU device setup code, its `amd_ip_funcs` callbacks drive lifecycle transitions.

Ring integration occurs through `adev->gfx.gfx_ring[]` and `adev->gfx.compute_ring[]`. Early init assigns function tables; software init allocates ring objects and binds their EOP IRQ source and interrupt type; hardware init programs CP ring registers and validates command execution.

Firmware integration is through `adev->gfx.pfp_fw`, `me_fw`, `ce_fw`, and `rlc_fw`. Version fields in `adev->gfx` are populated from firmware headers and later used by microcode upload routines.

RLC integration is through `adev->gfx.rlc`: save/restore buffers, clear-state BOs, clear-state command data, GPU addresses, callback functions, and power-gating register bases. CP clear-state startup also consumes `adev->gfx.rlc.cs_data`.

Interrupt integration is through `adev->gfx.eop_irq`, `priv_reg_irq`, and `priv_inst_irq`. `gfx_v6_0_set_irq_funcs()` installs handler tables; `gfx_v6_0_sw_init()` registers concrete legacy client IDs and source IDs.

Power management integration is exposed via `set_clockgating_state` and `set_powergating_state`. These callbacks inspect `adev->cg_flags` and `adev->pg_flags` and toggle CGCG, MGCG, CP PG, GDS PG stubs, static/dynamic per-CU PG, and GFX PG controls.

Userspace-visible configuration is cached in `adev->gfx.config` and `adev->gfx.cu_info`, including backend disable masks, raster config per SE/SH, tiling mode array, GB address config, CU bitmaps, active CU count, and always-on CU masks.

## Risks

The code is highly register-order sensitive. Small changes to register programming order, delay placement, or interrupt enablement can break ring bring-up, firmware upload, RLC state, power transitions, or GPU idle detection.

ASIC handling is mostly switch-based. Unsupported `adev->asic_type` paths use `BUG()` in some places and log errors in others, so adding or reusing this block for another ASIC requires a complete constants, firmware-name, raster-config, and tiling review.

The tiling table is large and hand-encoded per ASIC. Mistakes in tile mode, bank, split, pipe, or row-size calculations would affect memory layout and can surface as rendering corruption rather than obvious initialization failures.

Harvested hardware paths for render backends, TCCs, and CUs depend on disable masks read from hardware and user disable masks. Incorrect bit width assumptions can produce bad raster mapping, suboptimal TCC steering, or invalid CU masks.

Several power-management helpers are no-ops or commented out, including SCLK slowdown hooks, GDS PG, and CP PG table initialization. Callers may expect hooks to exist, but this implementation only partially implements the advertised gating surface.

Ring pointer handling assumes the ring pointer belongs to one of the three known rings and calls `BUG()` otherwise. Any future ring expansion must update pointer get/set logic, IRQ type mapping, and CP register programming together.

Fault handling maps only ring IDs 0, 1, and 2. Unexpected ring IDs are ignored for EOP and fault handling, which avoids crashes but can hide unexpected hardware interrupt routing.

The RLC save/restore register list is named for Verde but is assigned unconditionally for all GFX6 ASICs. That may be intentional for the SI family, but it is a compatibility hotspot for ASIC-specific power-management behavior.

## Test/build signals

Build coverage should compile this file with the AMDGPU driver and the generated SI/GFX6 register headers. Important compile-time signals include type compatibility of the function tables, availability of packet/register macros, and the exported `gfx_v6_0_ip_block` symbol for other AMDGPU code.

Runtime initialization signals are firmware request success for PFP, ME, CE, and RLC; successful RLC BO allocation; successful graphics and compute `amdgpu_ring_init()` calls; successful RLC firmware upload; and successful ring tests via `amdgpu_ring_test_helper()`.

The built-in ring tests write `mmSCRATCH_REG0` through both direct ring packets and scheduled IBs, then verify the value changes to `0xDEADBEEF`. Failures return allocation errors, fence wait errors, `-ETIMEDOUT`, or `-EINVAL`.

Idle/power validation signals include `gfx_v6_0_wait_for_idle()` returning before `adev->usec_timeout`, no timeout waiting for RLC SERDES busy registers, stable GUI idle interrupt toggling, and correct behavior when entering/exiting clockgating or powergating states.

Interrupt validation should confirm EOP fence processing on graphics ring 0 and compute rings 0/1, plus scheduler fault signaling for privileged register and instruction interrupts. Error logs from `gfx_v6_0_priv_reg_irq()` and `gfx_v6_0_priv_inst_irq()` indicate command-stream fault paths were exercised.
