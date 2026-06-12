# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dml/dcn10/dcn10_fpu.c

## Purpose

This file centralizes DCN1.0 floating-point-sensitive Display Mode Library setup and resource-construction adjustments. It defines DCN1.0 IP and SOC bounding-box defaults in DML-native structures and provides the public FPU-protected constructor hook `dcn10_resource_construct_fp()`.

The file documents the DC display FPU convention: public entry points in this file must be called with floating-point access already enabled by the caller, must not wrap themselves in `DC_FP_START/END`, and must assert FP state with `dc_assert_fp_enabled()`.

## Important APIs/Data Structures

- `dcn1_0_ip`: `struct _vcs_dpi_ip_params_st` containing DCN1.0 DML IP limits. It defines buffer sizes, chunk sizes, max DPP/writeback counts, scaler throughput and ratios, tap limits, line-buffer properties, delay subtotals, cstate latency, and known model bug flags.
- `dcn1_0_soc`: `struct _vcs_dpi_soc_bounding_box_st` containing DCN1.0 SOC defaults. It covers stutter/urgent/writeback latencies, DRAM timing, channel/interleave properties, VMM page size, fabric return width, DCFCLK round-trip latency, and DRAM clock-change latency.
- `dcn10_resource_construct_fp(struct dc *dc)`: exported setup hook that adjusts DCN1.0/1.01 resource and bounding-box values for specific ASIC versions, memory-channel configurations, and revisions.

## Control Flow

`dcn10_resource_construct_fp()` first asserts that FP access is enabled. For `DCN_VERSION_1_01`, it reduces DML and legacy DCN IP max DPP count to three and updates DRAM clock-change latency to a DCN1.01-specific value. For Raven RV1 F0 ASIC revisions it lowers urgent latency, disables DMCU through debug options, and increases the maximum fabric/DRAM bandwidth.

The function then derives `dc->dcn_soc->number_of_channels` from `dc->ctx->asic_id.vram_width / ddr4_dram_width`, asserts that the result is less than three, and works around old SBIOS data by defaulting zero channels to two. If the system is single-channel, it rewrites all fabric/DRAM bandwidth voltage points to single-channel values, with a special RV1 F0 maximum-bandwidth adjustment.

## Dependencies

The file includes `dcn10/dcn10_resource.h` for DCN1 resource definitions and constants, `resource.h` for shared resource structures, `dcn10_fpu.h` for its public declaration, and `amdgpu_dm/dc_fpu.h` for `dc_assert_fp_enabled()`.

It depends on ASIC/version macros and constants visible through those includes, including `DCN_VERSION_1_01`, `ASICREV_IS_RV1_F0`, `ddr4_dram_width`, and `ddr4_dram_factor_single_Channel`.

## Integration Points

`dcn10_resource_construct_fp()` is intended to be called by the DCN1 resource construction path after FP protection has been established. It mutates both DML-native state (`dc->dml.ip.max_num_dpp`) and legacy DCN bounding-box/IP state (`dc->dcn_soc`, `dc->dcn_ip`), so it sits at the boundary between resource-pool construction, ASIC identification, and bandwidth modeling.

The global `dcn1_0_ip` and `dcn1_0_soc` structures are DML initialization inputs for DCN1.0. They mirror many constants also represented in the older `dcn_calcs.c` defaults, but in `_vcs_dpi_*` layout used by Display Mode Library instances.

## Risks

FPU protection is a correctness requirement. Calling `dcn10_resource_construct_fp()` without an outer `DC_FP_START/END` path should trigger `dc_assert_fp_enabled()` and indicates a caller bug. Adding new public FPU functions without the same convention risks kernel FPU misuse.

The constructor mutates shared `dc` state based on ASIC revision and channel count. Incorrect ASIC detection or bad `vram_width` data can produce wrong bandwidth limits, and the function has only a narrow workaround for zero channels. Single-channel bandwidth values are hard-coded and must remain consistent with the model assumptions.

The DCN1.01 path updates both DML and legacy structures. If future changes update only one side, DML validation and legacy DCN calculations can diverge.

## Test/Build Signals

Build signals include successful compilation with DCN1 resource support and no missing declarations for FPU helpers or ASIC macros. Runtime signals include no FP assertion warnings during DCN1 resource construction, correct DPP limits for DCN1.01, correct single-channel/two-channel bandwidth behavior, and stable modeset validation on RV/RV2 ASIC revisions.

Useful tests are display bring-up on DCN1.0, DCN1.01, RV1 F0, one-channel memory, and systems with old SBIOS channel reporting. Bandwidth validation should be checked after construction to confirm DML and `dcn_soc`/`dcn_ip` values are aligned.
