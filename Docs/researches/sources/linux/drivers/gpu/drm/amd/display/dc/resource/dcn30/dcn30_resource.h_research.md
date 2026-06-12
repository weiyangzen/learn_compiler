# Research: sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn30/dcn30_resource.h

## Purpose

This header exposes the DCN 3.0 resource-pool interface and selected DCN3 validation, DML, writeback, color, bounding-box, and firmware-assisted MCLK-switch helpers. It lets generic DC code and related DCN modules call into the DCN30 implementation without depending on its private register tables.

## Important APIs/Data Structures

- `TO_DCN30_RES_POOL(pool)` converts a generic `struct resource_pool *` into `struct dcn30_resource_pool *`.
- `struct dcn30_resource_pool` embeds `struct resource_pool base`.
- `extern struct _vcs_dpi_ip_params_st dcn3_0_ip` and `extern struct _vcs_dpi_soc_bounding_box_st dcn3_0_soc` expose DCN3 DML tables.
- `dcn30_create_resource_pool()` constructs the resource pool.
- Validation and DML APIs include `dcn30_validate_bandwidth()`, `dcn30_internal_validate_bw()`, `dcn30_calculate_wm_and_dlg()`, `dcn30_update_soc_for_wm_a()`, `dcn30_populate_dml_writeback_from_context()`, and `dcn30_populate_dml_pipes_from_context()`.
- Writeback/color APIs include `dcn30_set_mcif_arb_params()`, `dcn30_calc_max_scaled_time()`, `dcn30_acquire_post_bldn_3dlut()`, and `dcn30_release_post_bldn_3dlut()`.
- Stream and power APIs include `dcn30_add_stream_to_ctx()`, `dcn30_update_bw_bounding_box()`, `dcn30_can_support_mclk_switch_using_fw_based_vblank_stretch()`, `dcn30_setup_mclk_switch_using_fw_based_vblank_stretch()`, and `dcn30_find_dummy_latency_index_for_fw_based_mclk_switch()`.

## Control Flow

- ASIC initialization calls `dcn30_create_resource_pool()` and then operates on the returned generic pool and installed callback table.
- Bandwidth validation can enter through `dcn30_validate_bandwidth()` or through `dcn30_internal_validate_bw()` when callers already own DML pipe storage and want direct control over self-refresh-only fallback.
- DML calculation flow uses pipe population, SOC update, validation, and watermark/DLG calculation helpers declared here.
- Color-resource flow acquires a post-blend 3D LUT and shaper pair for an MPCC id, then releases the pair back into the resource context.
- MCLK-switch flow first asks whether firmware-based vblank stretch is supported for the current context, then applies setup that modifies watermark/p-state behavior.

## Dependencies

- Includes `core_types.h` for DC object, stream, state, resource, 3D LUT, transfer function, and validation declarations.
- Depends on DML types such as `display_e2e_pipe_params_st`, `_vcs_dpi_ip_params_st`, and `_vcs_dpi_soc_bounding_box_st`.
- Depends on writeback and MMHUBBUB enums such as `enum mmhubbub_wbif_mode`.
- Depends on clock/bandwidth table structures including `struct clk_bw_params`.

## Integration Points

- Generic resource code uses the constructor and callback-installed functions for DCN3 hardware.
- DML/FPU code calls the validation and watermark helpers while respecting FPU guard requirements in the implementation.
- Color management code uses the 3D LUT acquire/release helpers to allocate scarce MPC post-blend resources.
- Power-management and DMUB-related code use the MCLK-switch support helpers and bandwidth bounding-box updater.
- DCN3 derivatives can reuse these declarations when sharing DCN30 validation or writeback behavior.

## Risks

- `dcn30_internal_validate_bw()` exposes a lower-level validation contract with many output parameters; callers must pass correctly sized pipe arrays and valid output pointers.
- The DML globals are patched at runtime from BIOS/clock data and pipe fuses, so treating them as read-only tables is unsafe.
- 3D LUT acquire/release APIs require paired calls with matching `lut` and `shaper` pointers; mismatches can leak resource acquisition state.
- MCLK-switch helpers depend on context state and debug/cap flags, so callers should not bypass `dcn30_can_support_mclk_switch_using_fw_based_vblank_stretch()` before setup.

## Test/Build Signals

- Build signal: all declared functions must match definitions in `dcn30_resource.c` and any FPU/power/color callers.
- Validation signal: direct `dcn30_internal_validate_bw()` callers and callback-mediated validation should agree on pipe count and voltage-level behavior.
- Resource signal: repeated 3D LUT acquire/release cycles should exhaust and then fully restore the pool.
- Power signal: firmware MCLK-switch setup should only run after the support predicate succeeds.
