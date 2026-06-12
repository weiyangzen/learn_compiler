# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/gfx_v9_4_2.c

## Purpose

This file implements GFX 9.4.2 support routines for Aldebaran-class hardware. It covers golden register programming, SQ/debug/power-brake setup, shader-driven EDC GPR initialization workarounds, RAS counter/status handling, UTC/EA/SQ timeout telemetry, watchdog configuration, and exports `gfx_v9_4_2_ras`.

## Important APIs/Data Structures

- `gfx_v9_4_2_utc_type` and `gfx_v9_4_2_utc_block`: describe indexed UTC/ATC ECC counter groups, their dimensions, data registers, field masks, and clear values.
- Golden setting arrays: `golden_settings_gc_9_4_2_alde`, `golden_settings_gc_9_4_2_alde_die_0`, and `_die_1`.
- Shader arrays and register setup arrays: `vgpr_init_compute_shader_aldebaran`, `sgpr112_init_compute_shader_aldebaran`, `sgpr96_init_compute_shader_aldebaran`, `sgpr64_init_compute_shader_aldebaran`, plus their `*_init_regs_aldebaran` register-state tables.
- `gfx_v9_4_2_edc_counter_regs[]` and `gfx_v9_4_2_ras_fields[]`: map GFX SRAM EDC registers to named SEC/DED fields.
- Exported functions declared by the header: `gfx_v9_4_2_init_golden_registers()`, `gfx_v9_4_2_init_sq()`, `gfx_v9_4_2_debug_trap_config_init()`, `gfx_v9_4_2_set_power_brake_sequence()`, and `gfx_v9_4_2_do_edc_gpr_workarounds()`.
- `gfx_v9_4_2_ras_ops` and `gfx_v9_4_2_ras`: RAS ops and wrapper object, including `enable_watchdog_timer`.

## Control Flow

The EDC GPR workaround path starts at `gfx_v9_4_2_do_edc_gpr_workarounds()`. It exits unless GFX RAS is supported and skips GPU reset paths. It then runs SGPR and VGPR initialization. `gfx_v9_4_2_run_shader()` allocates an IB, copies shader dwords into it, emits `PACKET3_SET_SH_REG` state, sets the shader address and writeback pointer through user data registers, emits `PACKET3_DISPATCH_DIRECT`, and schedules the IB on a compute ring. SGPR initialization coordinates three dispatches with a writeback buffer and fence waits so wave coverage across SIMDs can be checked before waves are released with `0xdeadbeaf`.

RAS count flow is split between SRAM counters and UTC/ATC counters. `gfx_v9_4_2_query_ras_error_count()` zeroes `ras_err_data`, reads and clears SRAM counters through `gfx_v9_4_2_query_sram_edc_count()`, then reads and clears indexed UTC counters through `gfx_v9_4_2_query_utc_edc_count()`. Status flow uses `gfx_v9_4_2_query_ras_error_status()` to query EA status, UTC ECC status, and SQ watchdog timeout status; reset flow clears the same classes.

Initialization helpers have narrower flows: golden registers are programmed by die ID, SQ setup enables XNACK chain behavior when MEC firmware is new enough, debug trap setup iterates VMIDs under `srbm_mutex`, and power brake setup writes broadcast throttle/stall pattern registers.

## Dependencies

The file depends on AMDGPU core objects (`struct amdgpu_device`, rings, IBs, fences, CU info), SOC15 helpers, generated GFX 9.4.2 offset/mask headers, `gfx_v9_0.h` for the shared selector used by power brake setup, `gfx_v9_4_2.h` for public declarations, and `amdgpu_ras.h`/`amdgpu_gfx.h` for RAS and graphics structures. It uses kernel allocation, delay, mutex, and DMA fence APIs through the included AMDGPU/kernel context.

## Integration Points

- Compute rings `adev->gfx.compute_ring[0]` and `[1]` execute the cleaner/workaround shaders.
- IB allocation and scheduling integrate with AMDGPU's direct IB pool and scheduler through `amdgpu_ib_get()`, `amdgpu_ib_schedule()`, `amdgpu_ib_free()`, and `dma_fence_wait()`.
- RAS integration is via `gfx_v9_4_2_ras`, whose ops are called by the AMDGPU RAS block framework.
- Register indexing is serialized through `adev->grbm_idx_mutex`; VMID debug trap selection uses `adev->srbm_mutex`.
- Watchdog behavior reads global `amdgpu_watchdog_timer` configuration and programs `SQ_TIMEOUT_CONFIG`.

## Risks

- Shader dispatch workarounds are sensitive to compute-ring readiness, CU topology, wave placement, register resource settings, writeback memory layout, and fence completion. A mismatch can leave GPRs uncleared or hang halted waves.
- `gfx_v9_4_2_do_edc_gpr_workarounds()` ignores return values from SGPR/VGPR init and always returns `0`, so callers do not see failures except through logs.
- Several loops assume bounds such as `CU_ID_MAX`, `SIMD_ID_MAX`, and `WAVE_ID_MAX`; topology changes beyond these constants would make coverage reporting incomplete.
- Indexed register programming must always restore broadcast selection to avoid leaking GRBM index state into other driver paths.
- `gfx_v9_4_2_log_cu_timeout_status()` uses `if (!((i << 1) & status))`, which is unusual for checking per-wave bits and is worth reviewing against the hardware status-bit layout.
- RAS counter paths clear counters after reads. This is correct for polling but can erase evidence before another diagnostic consumer observes it.

## Test/Build Signals

- Build signals include successful compilation against `gc_9_4_2_offset.h` and `gc_9_4_2_sh_mask.h`, and correct structure compatibility with `amdgpu_ras_block_hw_ops`.
- Golden-register tests should confirm die-specific channel steering values are applied for die IDs `0` and `1`, with a warning for invalid IDs.
- EDC workaround runtime signals are `Init SGPRS Successfully` and `Init VGPRS Successfully`, plus absence of `wave coverage failed` or fence timeout logs.
- RAS tests should inject or expose SEC/DED counts and verify `ras_err_data.ce_count`/`ue_count`, subblock logs, and counter clearing.
- SQ watchdog tests should program timeout config, trigger timeout status, log SE/SH/CU and wave state, and clear status afterward.
