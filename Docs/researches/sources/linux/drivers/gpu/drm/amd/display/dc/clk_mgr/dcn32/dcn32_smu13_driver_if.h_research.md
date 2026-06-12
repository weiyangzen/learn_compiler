# Research: sources/linux/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn32/dcn32_smu13_driver_if.h

## Purpose
This header defines the SMU13 driver-interface pieces used by DCN32 display clock management: PPCLK identifiers, watermark table structures, watermark flags, and SMU table IDs.

## Important APIs/Data Structures
- `SMU13_DRIVER_IF_VERSION` identifies the expected firmware interface version.
- `PPCLK_e` enumerates clock domains including GFXCLK, SOCCLK, UCLK, FCLK, video clocks, DISPCLK, DPPCLK, DPREFCLK, DCFCLK, and DTBCLK.
- `WatermarkRowGeneric_t`, `Watermarks_t`, and `WatermarksExternal_t` define the external watermark table sent to PMFW.
- `WATERMARKS_FLAGS_e` classifies watermark rows as clock range, dummy p-state, MALL, or count.
- `TABLE_*` constants identify PMFW tables; DCN32 uses `TABLE_WATERMARKS` for watermark transfer.

## Control Flow
The header is declarative. `dcn32_clk_mgr.c` fills `WatermarksExternal_t`, and `dcn32_clk_mgr_smu_msg.c` uses the table ID when issuing transfer messages.

## Dependencies
The header relies on fixed-width integer types being available from surrounding includes. It does not include other headers itself.

## Integration Points
`PPCLK_e` values are packed into SMU hard-min messages and used in DPM queries. `WatermarksExternal_t` is allocated in GPU memory by the DCN32 clock manager, populated from bandwidth watermark data, and transferred to PMFW.

## Risks
This file is firmware ABI. Mismatched PPCLK enum values, table IDs, or watermark layout will cause firmware to interpret requests incorrectly. The compact watermark row carries only setting and flags, so the richer range semantics must already be encoded in the driver-side watermark table selection.

## Test/Build Signals
Build success confirms type use across DCN32 clock-manager files. Runtime signals include correct DPM frequency responses for each `PPCLK_e`, successful hard-min requests, and successful watermark table transfer using `TABLE_WATERMARKS`.
