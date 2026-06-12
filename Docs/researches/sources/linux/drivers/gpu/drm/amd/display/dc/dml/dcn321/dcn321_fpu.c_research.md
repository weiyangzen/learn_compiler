# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dml/dcn321/dcn321_fpu.c

## Purpose
This file defines DCN3.21 DML IP/SOC bounding-box defaults and updates them from runtime clock, BIOS, debug, and override data. It prepares the DML1 and DML2 bandwidth models for a DCN3.21 ASIC variant while using the DCN32 DML project implementation.

## Important APIs/data structures
The file exports `dcn321_update_bw_bounding_box_fpu`. Global mutable defaults are `dcn3_21_ip` (`struct _vcs_dpi_ip_params_st`) and `dcn3_21_soc` (`struct _vcs_dpi_soc_bounding_box_st`). Important private helpers include `get_optimal_ntuple`, `calculate_net_bw_in_kbytes_sec`, sorted voltage-state table insertion/removal helpers, `override_max_clk_values`, `build_synthetic_soc_states`, and `dcn321_get_optimal_dcfclk_fclk_for_uclk`.

The bounding box captures DCFCLK/FCLK/UCLK/dispclk/dppclk/PHY/DTB/DSC clocks, fabric/DRAM/return-bus bandwidth percentages, latency overrides, MALL allocation, DSC limits, DET size, chunk sizes, line buffer limits, VM controls, and DML2 bbox override mirrors.

## Control flow
`dcn321_update_bw_bounding_box_fpu` asserts FPU availability, applies `dc->config` and `dc->bb_overrides` latency/debug settings, queries BIOS SoC and VRAM information when available, updates VCO/refclock fields from `clk_mgr` and BIOS, and then builds clock limits from `bw_params`. If `dc->debug.use_legacy_soc_bb_mechanism` is set, it constructs DCFCLK/UCLK states using a legacy merge of STA targets and PMFW DPM entries. Otherwise it calls `build_synthetic_soc_states`, which builds points of interest from DCFCLK STA targets, max DCFCLK, UCLK DPMs, and FCLK DPMs, removes unsupported or duplicate states, rounds to coarse DPM levels, and assigns state indices.

After the table is ready, the function reinitializes `dc->dml` and current-state DML with `dml_init_instance(..., DML_PROJECT_DCN32)`. It then copies the clock table and latency/channel overrides into `dc->dml2_options.bbox_overrides` when clock manager data is available.

## Dependencies
The file includes `clk_mgr.h`, `resource.h`, `dcn321_fpu.h`, DCN32/DCN321 resource headers, and `dml/dcn32/display_mode_vba_util_32.h`. It depends on `dml_init_instance`, DML struct definitions, BIOS callbacks, `dc_assert_fp_enabled`, `ASSERT`, clock manager bandwidth tables, and `dcn32_calc_num_avail_chans_for_mall`.

## Integration points
Resource initialization code calls `dcn321_update_bw_bounding_box_fpu` when clock/BIOs data changes or the DCN321 device is brought up. The function updates both DML1 (`dc->dml`, current-state `bw_ctx.dml`) and DML2 override structures, so it bridges legacy and newer bandwidth validation paths.

## Risks
The globals are mutable and reused, so repeated calls depend on the latest overrides and can carry state forward. Clock table construction has many array-bound assumptions around `MAX_NUM_DPM_LVL` and `DC__VOLTAGE_STATES`; the legacy path asserts and returns if too many states are produced. Unit conversions mix ns, us, MHz, MTS, and BIOS 100 ns units. The synthetic table manipulates sorted entries in place, making off-by-one errors or zero DPM counts risky.

## Test/build signals
Build signals cover struct field availability and helper linkage. Runtime signals include FPU assertions, `ASSERT(0)` on excessive states, successful `dml_init_instance`, and display validation behavior across AC/DC clock limits, VBIOS channel overrides, MALL sizing, DML2 creation, and PMFW clock-table variations.
