# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dml/dcn314/dcn314_fpu.c

## Purpose

This file provides the DCN314 floating-point DML integration layer. It defines the DCN3.14 IP parameters and SoC bounding box defaults, updates them from runtime clock/bandwidth data, initializes the DML instance for `DML_PROJECT_DCN314`, and customizes DML pipe parameters from the current display state.

## Important APIs/data structures

- `dcn3_14_ip` is a global `_vcs_dpi_ip_params_st` instance containing DCN314 hardware capabilities and buffer limits, including DET size, return buffer size, DSC count, line buffer properties, DPP/OTG limits, cursor buffer sizing, DCC support, and scaler constraints.
- `dcn3_14_soc` is a static `_vcs_dpi_soc_bounding_box_st` with default clock states, latency values, bandwidth percentages, bus widths, channel/page settings, and spread-spectrum parameters.
- `dcn314_update_bw_bounding_box_fpu(...)` updates SoC/IP limits from `clk_bw_params`, patches the bounding box, and initializes `dc->dml`.
- `dcn314_populate_dml_pipes_from_context_fpu(...)` calls the DCN31x pipe population helper, then applies DCN314-specific vblank, HostVM, immediate flip, DET allocation, DSC, and ODM policy adjustments.
- Internal helpers include `is_dual_plane`, `micro_sec_to_vert_lines`, and `get_vertical_back_porch`.

## Control flow

`dcn314_update_bw_bounding_box_fpu` asserts FPU access, optionally replaces default clock state data with entries from `bw_params->clk_table`, updates channel width/count, finds maximum DISPCLK and DPPCLK across the clock table, maps each clock table entry to the closest existing voltage state by DCFCLK, fills dependent and independent clocks, adjusts the VCO speed from max DISPCLK, calls `dcn20_patch_bounding_box`, and finally calls `dml_init_instance` with the DCN314 project ID.

`dcn314_populate_dml_pipes_from_context_fpu` asserts FPU access and delegates the baseline population to `dcn31x_populate_dml_pipes_from_context`. It then iterates active pipes, computes nominal vblank from the default microsecond budget and timing, clamps vblank against sync/back-porch requirements and the 1023-line maximum, detects upscaling, applies HostVM policy when no debug override is set, forces immediate flip support, resets selected DML source/DCC/DSC fields, and derives DSC input bpc from timing color depth when DSC is enabled. After the loop, it selects a detile buffer policy based on single-pipe unbounded request eligibility, debug CRB allocation, or multi-display upscaled cases, enables 4:1 ODM support when forced by debug, and applies seamless boot ODM combine policy for eligible eDP streams.

## Dependencies

The file includes display clock/resource headers, DCN31 hubbub support, its own header, DCN20 and DCN31 FPU helpers, `dml/display_mode_vba.h`, and `dml/dml_inline_defs.h`. It calls `dc_assert_fp_enabled`, `dcn20_patch_bounding_box`, `dml_init_instance`, `dcn31x_populate_dml_pipes_from_context`, `dml_ceil`, and display-core macros/helpers such as `ASSERT`, `min`, and `max`. It reads fields from `dc`, `dc_state`, `resource_context`, `pipe_ctx`, `dc_crtc_timing`, stream adjustment/debug state, hubbub RIOMMU state, and plane state.

## Integration points

This is the DCN314 hook between display core resource validation and the generic DML engine. It consumes SMU/clock manager bandwidth tables through `clk_bw_params`, hardware resource counts from `dc->res_pool`, debug policy knobs from `dc->debug`, VM policy from `dc->vm_pa_config` and hubbub state, and stream/plane timing state from `dc_state`. Its outputs are the initialized `dc->dml` bounding box and the populated `display_e2e_pipe_params_st` array used by later mode support, bandwidth, and register calculations.

## Risks

- `dcn3_14_soc` is static mutable state; updates from one call persist and must remain consistent with the current DC instance and clock table.
- The clock-table remapping assumes a valid number of entries and nonzero channel count, guarded by assertions but still dependent on correct SMU data.
- When only one DPM level is provided, the code promotes to the highest default voltage state and may adjust DCFCLK as a workaround, which can affect validation conservatism.
- `dcn314_populate_dml_pipes_from_context_fpu` uses `pipes[i]` for HostVM assignment inside a loop that otherwise writes `pipes[pipe_cnt]`; if inactive pipes exist before active ones, this index mismatch is a notable maintenance and behavior risk.
- DET buffer sizing is policy-heavy and depends on single-pipe format, rotation, width, debug flags, stream count, and upscaling. Mistakes can force unnecessary pipe splits or understate bandwidth needs.
- The functions require FPU-enabled context, and misuse outside that guard can violate kernel FPU rules.

## Test/build signals

Build coverage should validate all struct fields, constants, and helper declarations against the display core and DML headers. Runtime tests should cover default-clock and SMU-clock-table bounding box initialization, single-entry and multi-entry clock tables, memory channel overrides, pipe population with inactive pipe gaps, single non-dual-plane unbounded request eligibility, dual-plane exclusion, three-or-more stream upscaled DET reduction, debug CRB allocation, forced ODM 4:1 support, seamless boot ODM combine, HostVM override/no-override behavior, immediate flip forcing, and DSC input bpc mapping for 8/10/12 bpc timings.
