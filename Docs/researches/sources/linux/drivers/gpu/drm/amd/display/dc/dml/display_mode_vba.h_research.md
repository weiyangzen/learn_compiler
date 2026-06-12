# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dml/display_mode_vba.h

## Purpose
This header defines the public VBA-mode DML interface and the central `vba_vars_st` state structure used by the implementation. It declares mode-support entry points, a large set of generated getters for calculated DML outputs, helper calculations, and the workbook-style storage used to pass inputs, intermediates, and outputs between DML phases.

## Important APIs/Data Structures
- `ModeSupportAndSystemConfiguration(struct display_mode_lib *mode_lib)` is the exported mode-support setup function implemented in `display_mode_vba.c`.
- `dml_get_attr_decl(attr)` declares scalar getters such as `get_wm_urgent()`, `get_return_bw()`, `get_tcalc()`, and `get_unbounded_request_enabled()`.
- `dml_get_pipe_attr_decl(attr)` declares per-pipe getters such as `get_dppclk_calculated()`, `get_vratio_prefetch_l()`, `get_refcyc_per_line_delivery_l_in_us()`, `get_vstartup()`, and `get_surface_size_in_mall()`.
- Explicit helpers include `dml_get_voltage_level()`, `get_total_immediate_flip_bytes()`, `get_total_immediate_flip_bw()`, `get_total_prefetch_bw()`, `get_total_surface_size_in_mall_bytes()`, `get_is_phantom_pipe()`, `PixelClockAdjustmentForProgressiveToInterlaceUnit()`, `Calculate256BBlockSizes()`, `CalculateMinAndMaxPrefetchMode()`, and `CalculateWriteBackDISPCLK()`.
- `struct vba_vars_st` is the core state container. It embeds SOC and IP parameter copies, many DCN limit inputs, per-plane arrays, per-voltage-state support matrices, clock and bandwidth intermediates, watermark outputs, MALL/DET/PTE/DCC fields, and debug caches.
- `struct DISPCLKDPPCLKDCFCLKDeepSleepPrefetchParametersWatermarksAndPerformanceCalculation`, `struct dml32_ModeSupportAndSystemConfigurationFull`, and `struct dummy_vars` provide scratch/dummy storage that mirrors generated DML calculation signatures.

## Control Flow
The header does not execute code, but it defines the contract used by the C implementation:
1. Callers provide or mutate `display_mode_lib` inputs.
2. Getters declared here trigger recalculation in `display_mode_vba.c` when cached inputs differ.
3. Recalculation and validation fill fields in `mode_lib->vba`.
4. Getters return values from the filled `vba_vars_st` arrays/scalars.

## Dependencies
- Forward-declares `struct display_mode_lib`.
- Depends on types and constants visible before or through `display_mode_lib.h` in users of the header, including `display_e2e_pipe_params_st`, `DmlPipe`, `SOCParametersList`, `Watermarks`, `ip_params_st`, `soc_bounding_box_st`, `DC__NUM_DPP__MAX`, `DC__VOLTAGE_STATES`, and many display/DML enums.
- The helper declarations use enums such as `source_format_class`, `dm_swizzle_mode`, `self_refresh_affinity`, and `writeback_config`.

## Integration Points
- This header is the shared ABI between DML callers and `display_mode_vba.c`.
- The `vba_vars_st` field names are referenced directly by generated/ported DML calculation code, so field spelling and array dimensions are integration-sensitive.
- The getter declarations allow other display code to query selected calculated outputs without directly knowing `vba_vars_st` internals.
- The state structure bridges high-level DC pipe parameters, SOC/IP bounding boxes, DML validation status, and low-level RQ/DLG-style timing outputs.

## Risks
- `vba_vars_st` is very large and mixes inputs, intermediates, outputs, debug caches, and scratch fields. Incorrect reuse or stale fields can be hard to diagnose.
- Many arrays are sized by `DC__NUM_DPP__MAX` or `DC__VOLTAGE_STATES`; all callers must respect these upper bounds.
- Some field names are duplicated in similar forms, for example `DCCEnable`/`DSCEnable` and several swath/bandwidth variants, increasing maintenance risk.
- The header relies on external type visibility rather than including every dependency itself, so include-order changes can break compilation.
- The state is tightly coupled to generated spreadsheet logic and hardware validation assumptions; refactoring without golden-output checks is risky.

## Test/Build Signals
- Compile failures in DML consumers are the primary signal for missing type dependencies or declaration drift.
- Behavior should be validated through DML mode-support tests that compare getter outputs and `vba_vars_st` fields against known vectors.
- High-risk scenarios include multiple voltage states, hsplit/ODM, MALL modes, DSC, writeback, VM/HostVM, DCC, interlace, and chroma formats.
