# Research: sources/linux/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn20/dcn20_clk_mgr.h

## Purpose

This header exports shared DCN 2.0 clock-manager helpers used by DCN2 and later clock-manager variants.

## Important APIs/Data Structures

- `dcn2_update_clocks()` and `dcn2_update_clocks_fpga()` provide normal and FPGA update paths.
- `dcn20_update_clocks_update_dpp_dto()` and `dcn20_update_clocks_update_dentist()` expose shared DCCG/dentist sequencing.
- `dcn2_init_clocks()`, `dcn2_get_clock()`, and `dcn2_read_clocks_from_hw_dentist()` expose common state helpers.
- `dcn20_clk_mgr_construct()` constructs a DCN2 clock manager.
- `dentist_get_did_from_divider()` exposes divider-to-DID conversion.

## Control Flow

The header itself has no runtime flow. It allows DCN201, DCN30, DCN301, DCN31, and FPGA paths to reuse DCN2 update helpers and dentist/DPP DTO sequencing.

## Dependencies

Declarations depend on `struct clk_mgr`, `struct clk_mgr_internal`, `struct dc_state`, `struct dc_context`, `struct pp_smu_funcs`, `struct dccg`, `enum dc_clock_type`, and `struct dc_clock_config` being available through included compilation units.

## Integration Points

This is a central cross-generation interface: later ASIC managers call the DPP DTO and dentist helpers while layering their own SMU messages, watermark tables, and low-power state policy.

## Risks

Shared helper semantics are tied to DCN2 hardware assumptions. Later generations that reuse them must ensure dentist registers, DCCG DTO behavior, and pipe indexing match. The constructor declaration is specific to DCN20, while helper names are generic enough to invite reuse beyond the intended hardware family.

## Test/Build Signals

Successful builds of DCN201/DCN30/DCN31 code against this header are the main compile signal. Runtime validation comes from those generations successfully reusing DPP DTO and dentist update ordering.
