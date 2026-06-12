# Research: sources/linux/drivers/gpu/drm/amd/display/dc/inc/dcn_calcs.h

## Purpose
`dcn_calcs.h` defines the legacy DCN bandwidth and watermark calculation interface. It provides spreadsheet-derived enums, a large internal variable block, SOC/IP bounding-box defaults, and APIs for bandwidth validation, clock extraction, PowerPlay/SMU updates, and swizzle interpretation.

## Important APIs/data structures
`enum dcn_bw_defs` encodes voltage levels, support decisions, scan directions, tiling/swizzle modes, pixel formats, output encodings, deep color levels, and DIO support states.

`struct dcn_bw_internal_vars` is the core scratch/state container for the calculation model. It stores SOC limits, IP limits, per-plane mode inputs, DCC/surface/output formats, scaling ratios/taps, voltage-level support matrices, DET/LB/swath sizing, prefetch metrics, VM/PTE/meta calculations, watermark values, urgent latency, stutter metrics, DCFCLK deep sleep, DPP/PHY/return bandwidth values, and DRAM clock-change support.

`struct dcn_soc_bounding_box` and `struct dcn_ip_params` define default SOC and IP limits, with extern defaults `dcn10_soc_defaults` and `dcn10_ip_defaults`.

Public APIs include `dcn_validate_bandwidth`, `dcn_get_soc_clks`, `dcn_bw_update_from_pplib_fclks`, `dcn_bw_update_from_pplib_dcfclks`, `dcn_bw_notify_pplib_of_wm_ranges`, `dcn_bw_sync_calcs_and_dml`, and `swizzle_mode_to_macro_tile_size`.

## Control flow
DC resource validation populates `dcn_bw_internal_vars` from `dc_state`, SOC/IP defaults, and clock data, evaluates support at voltage/clock states, then writes bandwidth and watermark decisions into the context. SMU update helpers refresh available FCLK/DCFCLK levels and notify firmware of watermark ranges.

## Dependencies
The header includes `bw_fixed.h` and `dml/display_mode_lib.h`, forward-declares `dc` and `dc_state`, and references PowerPlay clock-level structures and surface swizzle enums.

## Integration points
`core_types.h` embeds `dcn_bw_internal_vars` in `dc_state` and `display_mode_lib` in `bw_context`. Clock manager/resource code uses these calculations to determine clocks, watermarks, and validation status.

## Risks
The internal variable struct is very large and index-heavy, with fixed plane/state dimensions. Incorrect indexing or unit conversion can silently accept unsupported modes or overconstrain valid modes. Duplicate-looking fields in the source text indicate that compile-time checks are necessary.

## Test/build signals
Build signals include DCN bandwidth validation compilation and linkage of default bounding boxes. Runtime signals include correct mode validation, clock/watermark programming, SMU watermark notifications, DCC/swizzle handling, and stable behavior for multi-plane, writeback, scaling, and immediate-flip cases.
