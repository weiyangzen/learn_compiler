# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dml/dcn20/dcn20_fpu.h

## Purpose

This header declares the public FPU-protected DCN2x Display Mode Library helper surface implemented in `dcn20_fpu.c`. It lets non-FPU resource, validation, clock, and watermark code call into the centralized FPU implementation for DCN2.0, DCN2.01, and DCN2.1 behavior.

## Important APIs/Data Structures

The header includes `core_types.h` and declares functions that operate on `struct dc`, `struct dc_state`, `struct resource_context`, `display_e2e_pipe_params_st`, DML SOC bounding boxes, SMU clock tables, watermark ranges, and clock-manager bandwidth parameters.

The declarations group into several responsibilities:

- DML pipe/writeback population: `dcn20_populate_dml_writeback_from_context()`, `dcn20_populate_dml_pipes_from_context()`, `dcn21_populate_dml_pipes_from_context()`, and `dcn201_populate_dml_writeback_from_context_fpu()`.
- Watermark and DLG calculation: `dcn20_calculate_wm()`, `dcn20_calculate_dlg_params()`, `dcn20_fpu_set_wm_ranges()`, and `dcn21_clk_mgr_set_bw_params_wm_table()`.
- Writeback arbitration: `dcn20_fpu_set_wb_arb_params()`.
- Bounding-box management: `dcn20_cap_soc_clocks()`, `dcn20_update_bounding_box()`, `dcn20_patch_bounding_box()`, and `dcn21_update_bw_bounding_box_fpu()`.
- Validation and clock adjustment: `dcn20_validate_bandwidth_fp()`, `dcn21_validate_bandwidth_fp()`, and `dcn20_fpu_adjust_dppclk()`.

## Control Flow

There is no runtime control flow in the header. It contains an include guard, one include, and prototypes for implementation functions. Control flow is determined by callers and the implementation in `dcn20_fpu.c`.

## Dependencies

This header depends directly on `core_types.h` for core Display Core type definitions. Some parameter types are declared elsewhere in the wider DC include graph, such as `struct pp_smu_nv_clock_table`, `struct pp_smu_wm_range_sets`, `struct _vcs_dpi_soc_bounding_box_st`, `struct vba_vars_st`, `struct clk_bw_params`, `display_e2e_pipe_params_st`, and `struct mcif_arb_params`.

The implementation dependency is `dcn20_fpu.c`, where all public functions require caller-managed FP protection and call `dc_assert_fp_enabled()`.

## Integration Points

This header is used by DCN2x resource and validation code that needs DML calculations without embedding FP-sensitive logic in many source files. It forms the boundary between normal DC code and the FPU-isolated implementation.

The API surface connects resource contexts, DML pipe arrays, SMU/clock-manager clock data, watermark programming, writeback arbitration, and validation state. Most functions mutate caller-provided structures rather than returning newly allocated data.

## Risks

The header exposes many mutable low-level operations. Callers must pass correctly sized `pipes` arrays, valid `dc_state`/resource contexts, and appropriate voltage levels or pipe counts. The prototypes do not encode those invariants.

All functions are FPU-sensitive by implementation convention. The header name and `_fp` suffixes communicate this for some functions, but not every declaration has `_fp` in its name. Callers still need to wrap calls with the display FP protection path.

Because this header centralizes DCN2.0 and DCN2.1 declarations together, changes to shared types or signatures can affect several ASIC generations. Adding a new prototype should be paired with implementation-side FP assertions and clear caller ownership of modified state.

## Test/Build Signals

Build signals include clean compilation of all DCN2x consumers, especially resource files that call these helpers. Signature drift should show up as compiler errors in calls that pass DML pipe arrays, bounding boxes, or clock tables.

Runtime signals are inherited from `dcn20_fpu.c`: no FP assertion warnings at call sites, successful bandwidth validation, correct DML pipe population, stable watermark/DLG programming, and correct clock/bounding-box updates for DCN2.0, DCN2.01, and DCN2.1 paths.
