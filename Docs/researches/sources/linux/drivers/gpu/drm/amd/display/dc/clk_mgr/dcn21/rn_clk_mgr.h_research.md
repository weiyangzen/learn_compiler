# Research: sources/linux/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn21/rn_clk_mgr.h

## Purpose

This header declares Renoir DCN 2.1 clock-manager construction and external watermark tables.

## Important APIs/Data Structures

- `rn_clk_mgr_construct()` constructs the RN clock manager using shared internal storage, PP SMU functions, and DCCG.
- External `struct wm_table` declarations provide DDR4, LPDDR4, Green Sardine, single-rank, and periodic-retraining watermark tables.
- `struct rn_clk_registers` currently stores a DPREFCLK current-count field.

## Control Flow

There is no runtime control flow in the header. At compile time it lets resource setup call the RN constructor and lets the implementation reference watermark tables defined elsewhere.

## Dependencies

The header includes `clk_mgr.h`, `dm_pp_smu.h`, and `clk_mgr_internal.h`, tying it to DC clock-manager and PP SMU type definitions.

## Integration Points

The constructor declaration links DCN21 resource setup to `rn_clk_mgr.c`. The external watermark table declarations integrate the clock manager with DML/FPU-generated or ASIC-specific latency data used by bandwidth calculations and SMU watermark range programming.

## Risks

The external watermark tables must be provided by linked objects; missing definitions cause link failures. The minimal `rn_clk_registers` struct does not mirror all raw register capture performed internally, so it should not be treated as a complete hardware snapshot contract.

## Test/Build Signals

Compile and link success for `rn_clk_mgr_construct()` and all declared watermark tables are the primary build signals. Runtime validation comes from RN construction selecting the expected table and successfully notifying watermark ranges.
