# Research: sources/linux/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn401/dcn401_smu14_driver_if.h

## Purpose

This header provides a stripped-down SMU14 driver-interface subset for DCN401 display clock management. It defines PPCLK identifiers, watermark table layouts, and SMU table IDs needed by the DCN401 clock manager and SMU message helper.

## Important APIs and Data Structures

- `SMU14_DRIVER_IF_VERSION` is `0x1`, checked against firmware by the SMU helper.
- `PPCLK_e` enumerates DPM-capable clocks used by display: GFXCLK, SOCCLK, UCLK, FCLK, DCLK/VCLK, DISPCLK, DPPCLK, DPREFCLK, DCFCLK, DTBCLK, and count.
- `WatermarkRowGeneric_t` stores watermark setting, flags, and padding.
- `NUM_WM_RANGES` fixes the exposed watermark row count at four.
- `WATERMARKS_FLAGS_e` defines clock-range, dummy-pstate, MALL, and count values used in the watermark flags field.
- `Watermarks_t` and `WatermarksExternal_t` define the table layout sent to SMU, with spare and MMHUB padding fields.
- `TABLE_*` constants define SMU table IDs, including `TABLE_WATERMARKS`.

## Control Flow

The header has no executable logic. Its values are read by the clock manager while building watermark tables and packing SMU messages. `PPCLK_e` values are encoded into firmware command parameters by the SMU message layer.

## Dependencies

The header uses integer typedefs such as `uint8_t` and `uint32_t`; consumers must include the common OS/core type headers before or alongside it. It is intentionally smaller than a full SMU driver interface and therefore only covers the DAL interfaces needed by these files.

## Integration Points

`dcn401_clk_mgr.c` uses `PPCLK_e` to decide DPM support and to request hard-min clocks. `dcn401_clk_mgr_smu_msg.c` uses the version, PPCLK values, and table IDs when checking firmware compatibility and issuing messages. Watermark structures are allocated in GART memory and transferred to SMU during watermark notification.

## Risks

Because this is explicitly a stripped-down interface, it can drift from the full firmware header if new fields or IDs are needed. `PPCLK_e` numeric values are part of the firmware ABI; changing enum order would break parameter packing. Watermark table padding must remain layout-compatible with SMU expectations.

## Test and Build Signals

Build signals include successful compilation with the common AMD display type headers and no enum/table ID conflicts. Runtime signals include `dcn401_smu_check_driver_if_version()` returning true, watermark table transfers being accepted, and DPM queries returning valid frequencies for the PPCLK IDs used by the clock manager.
