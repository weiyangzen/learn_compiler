# Research: sources/linux/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn31/dcn31_smu.h

## Purpose

This header defines the DCN31 PMFW display-clock interface used by the clock manager, including DPM clocks, watermarks, metrics/table IDs, idle optimization bits, and SMU helper prototypes.

## Important APIs/Data Structures

- `PMFW_DRIVER_IF_VERSION`, `TABLE_*`, workload bits, and throttler status bits describe firmware contract constants.
- `DpmClocks_t` contains DCF/DISP/DPP/SOC/VCN clock arrays, SOC voltages, DF p-states, enabled-level counts, and GFX min/max clocks.
- `WatermarkRowGeneric_t`, `Watermarks_t`, and `struct dcn31_watermarks` define the watermark table layout.
- `DfPstateTable_t` and `WCK_RATIO_e` describe memory p-states and DDR5 WCK ratios.
- `struct dcn31_smu_dpm_clks` pairs a DPM table pointer with a GPU address.
- `union display_idle_optimization_u` packs DF request, PHY refclk, and S0i2-ready bits.
- Function prototypes expose all DCN31 SMU operations used by the clock manager.

## Control Flow

The header has no executable control flow. The clock manager allocates GPU-visible instances of these structures, transfers DPM and watermark tables through SMU helper calls, and uses the resulting data to populate bandwidth parameters.

## Dependencies

The header expects fixed-width integer types, `bool`, `union large_integer`, `struct clk_mgr_internal`, and `enum dcn_zstate_support_state` to be visible from including context. The implementation is `dcn31_smu.c`.

## Integration Points

This is the ABI boundary between DCN31 display clock-management code and PMFW. `dcn31_clk_mgr.c` relies on these table layouts for DPM parsing and watermark range construction, and `dcn31_smu.c` relies on the table IDs and helper prototypes.

## Risks

Local copies of PMFW structures can drift from firmware, especially DPM counts, WCK ratio meanings, and watermark row layout. The header includes many constants beyond the immediate clock path, increasing maintenance surface. Incorrect GPU address handling or struct packing would cause SMU to read invalid tables.

## Test/Build Signals

Build signals include successful compilation of DCN31 SMU and clock-manager files. Runtime signals include valid DPM table contents, accepted watermark transfers, correct p-state bandwidth parameters including WCK ratios, and successful Z-state/DTBCLK SMU calls.
