# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dml2_0/display_mode_core_structs.h

## Purpose

`display_mode_core_structs.h` is the central data-model header for the DML 2.0 core. It defines project, format, tiling, output, policy, clock, MALL, pstate, and register enums plus the large input, scratch, support, and programming structures used by the mode support and mode programming algorithms.

## Important APIs/Data Structures

- Enums describe DML concepts such as project IDs, prefetch modes, MALL usage, output encoders, DP rates, output formats, source formats, rotation, swizzle modes, DSC policy, MPC/ODM policy, pstate/fclock support, writeback, immediate flip, unbounded requesting, and clock override policy.
- `soc_state_bounding_box_st`, `soc_bounding_box_st`, and `ip_params_st` carry SOC clock, latency, bandwidth, memory, VM, buffer, DSC, cursor, and IP capability limits.
- `dml_plane_cfg_st`, `dml_surface_cfg_st`, `dml_timing_cfg_st`, `dml_output_cfg_st`, `dml_writeback_cfg_st`, `dml_hw_resource_st`, and `dml_clk_cfg_st` form `dml_display_cfg_st`, the main input description for a display configuration.
- `dml_mode_eval_policy_st` captures policy knobs for MPC/ODM, immediate flip, prefetch, pstate/stutter behavior, minimum DCFCLK, DET override, DCC scan assumptions, and synchronization.
- `dml_mode_support_info_st`, `mode_support_st`, and `mode_program_st` store support decisions, fail reasons, computed clocks, bandwidths, buffer sizes, prefetch data, watermarks, register-oriented values, and programming outputs.
- `display_mode_lib_scratch_st` moves large local-variable blocks and helper parameter structs out of function stack frames.
- `display_mode_lib_st` ties together project ID, policy, IP/SOC data, SOC states, support state, programming state, and scratch memory.
- The trailing `_vcs_dpi_dml_display_*` structs define DLG, TTU, ARB, plane RQ, and aggregate RQ register-shaped outputs.

## Control Flow

This header has no executable control flow, but it defines the state flow used by DML. Inputs enter through `dml_display_cfg_st`, `ip_params_st`, `soc_bounding_box_st`, `soc_states_st`, and `dml_mode_eval_policy_st`. Mode support populates `mode_support_st` and its `support` fail-reason block. Mode programming then consumes the selected support state and fills `mode_program_st`, including clocks, watermarks, prefetch timing, buffer sizing, and register-facing values.

The scratch structs mirror helper call boundaries such as `UseMinimumDCFCLK`, `CalculateWatermarksMALLUseAndDRAMSpeedChangeSupport`, `CalculateVMRowAndSwath`, `CalculateSwathAndDETConfiguration`, `CalculateStutterEfficiency`, and `CalculatePrefetchSchedule`.

## Dependencies

The header includes `display_mode_lib_defines.h`, `dml_top_types.h`, and `dml_top_display_cfg_types.h`. It depends on DML typedefs such as `dml_uint_t`, `dml_float_t`, and `dml_bool_t`, fixed array-size macros such as `__DML_NUM_PLANES__`, and DML2 top-level TDLUT enums.

The register typedefs at the bottom are consumed by utility print functions and by DML programming code that emits DCHUB/DLG/TTU-style programming. The structure sizes and field order are part of an implicit ABI inside this DML subtree.

## Integration Points

`display_mode_lib_st` is the primary integration object shared by the core APIs declared in `display_mode_core.h`. Display-mode callers populate its IP/SOC/policy state and pass input display configs; the core writes support and programming results back into the same object.

The display config structs integrate frontend display state with the DML model: surfaces map format, pitch, DCC, and tiling; planes map viewport, scaler, VM, cursor, MALL, and TDLUT details; timing/output/writeback structs map stream and backend constraints. The register-shaped structs integrate DML output with lower-level register programming diagnostics and programming transfer.

## Risks

This file is a high-blast-radius contract. Field order, array dimensions, enum numeric values, or typedef changes can silently alter calculations across the DML core.

Most per-plane arrays are fixed to `__DML_NUM_PLANES__`. Callers must keep active surface counts, timing counts, and DPP mapping within those bounds or risk invalid memory access in implementation code.

The support and programming structs contain many parallel arrays indexed by plane, state, or combine mode. A mismatched index convention can produce plausible but wrong clock, prefetch, or register values.

Large scratch structs reduce stack pressure but make calculations stateful through `display_mode_lib_st`. Reusing a context without clearing relevant fields can leak stale intermediate values into later calculations.

## Test/Build Signals

Build coverage should compile every DML 2.0 core source that includes this header, with special attention to enum and struct field references. Behavioral signals include stable mode support/fail-reason output, valid per-plane register-derived values, and no out-of-bounds assertions for configurations near `__DML_NUM_PLANES__` and `__DML_MAX_STATE_ARRAY_SIZE__`.

Regression tests should exercise GPUVM/HostVM, DCC, 4:2:0 chroma, rotated scanout, ODM/MPC combine, DSC, writeback, MALL pstate/static-screen cases, immediate flip, and pstate/fclock/stutter calculations because those all have dedicated fields in this data model.
