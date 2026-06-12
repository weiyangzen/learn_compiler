# Research: sources/linux/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn30/dcn30_smu11_driver_if.h

## Purpose

This header defines the DCN30-facing subset of the SMU11 driver interface used for clock IDs, watermark table layout, and SMU table IDs.

## Important APIs/Data Structures

- `SMU11_DRIVER_IF_VERSION` is the expected firmware driver interface version.
- `PPCLK_e` enumerates DPM clock domains such as SOCCLK, UCLK, DCEFCLK, DISPCLK, PIXCLK, PHYCLK, and DTBCLK.
- `WatermarkRowGeneric_t`, `Watermarks_t`, and `WatermarksExternal_t` define the watermark table format transferred to PMFW.
- `WM_CLOCK_e` and `WATERMARKS_FLAGS_e` classify watermark rows.
- `TABLE_*` constants identify SMU tables, including `TABLE_WATERMARKS`.

## Control Flow

The header has no executable flow. DCN30 code fills `WatermarksExternal_t`, passes its GPU address to SMU, and sends `TABLE_WATERMARKS` transfer messages. Clock wrappers pack `PPCLK_e` values into message parameters.

## Dependencies

The file is standalone apart from standard integer type expectations from the including C files. It is included by DCN30 clock-manager and SMU message code.

## Integration Points

`dcn30_clk_mgr.c` uses `WatermarksExternal_t` and `PPCLK_e`; `dcn30_clk_mgr_smu_msg.c` checks `SMU11_DRIVER_IF_VERSION` and sends table IDs. The firmware must interpret this layout identically.

## Risks

This is an ABI contract with PMFW; any structure packing, enum value, version, or table ID drift can break watermark transfer or clock requests. The file only covers needed clock manager pieces, so it may not be a complete SMU11 interface.

## Test/Build Signals

Build signals include successful use of `PPCLK_*`, `WatermarksExternal_t`, and `TABLE_*` constants. Runtime signals include SMU driver interface version matching `0x40` and accepted watermark table transfers.
