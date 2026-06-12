# Research: sources/linux/drivers/gpu/drm/bridge/imx/imx8qxp-ldb.c

## Purpose

This file implements the i.MX8QXP LVDS Display Bridge/Pixel Mapper DRM bridge. It adapts the shared i.MX LDB helper to this SoC, configures the LVDS PHY, selects the display input, negotiates LVDS bus formats, and coordinates single-link or split dual-link LVDS operation with an optional companion LDB bridge.

## Important APIs/Data Structures

- `struct imx8qxp_ldb` wraps `struct ldb` with the device, two channel pointers, `pixel` and `bypass` clocks, a companion bridge, and the active channel number.
- `struct imx8qxp_ldb_channel` wraps `struct ldb_channel` with a channel PHY and display-interface ID.
- `imx8qxp_ldb_bridge_funcs` supplies the DRM bridge lifecycle: atomic state helpers, attach through `ldb_bridge_attach_helper`, mode validation, format negotiation, atomic check, mode set, enable, disable, and destroy.
- `imx8qxp_ldb_set_phy_cfg()` fills `phy_configure_opts_lvds` with 7 bits per lane/clock cycle, four lanes, split-link differential clock division, and slave status for a companion leg.
- `imx8qxp_ldb_bus_output_fmts` exposes supported LVDS outputs: 18-bit SPWG, 24-bit SPWG, 24-bit JEIDA, and `MEDIA_BUS_FMT_FIXED`.

## Control Flow

- `imx8qxp_ldb_probe()` allocates two managed bridge channels, gets the pixel and bypass clocks, initializes the common LDB helper, rejects configurations with more than one locally available channel, gets the active channel LVDS PHY, finds the next bridge, derives the DI ID from the DT graph, parses an optional companion LDB, enables runtime PM, and registers the bridge.
- Atomic check first delegates to `ldb_bridge_atomic_check_helper()`, validates the LVDS PHY configuration for the adjusted clock, and, for split-link with a companion, forwards the same check into the companion bridge.
- `mode_set` runtime-resumes the device, initializes and configures the PHY, mirrors bus formats into the companion leg, sets both bridge clocks to the adjusted pixel clock, selects the channel with `LDB_CH_SEL`, forces the pixel-link VSYNC polarity, writes early split-mode state, calls the LDB helper, programs HSYNC/VSYNC polarity in `SS_CTRL`, and forwards mode setting to the companion.
- Atomic pre-enable prepares both clocks, enable programs channel mode bits and powers on the PHY, and disable powers down/exits the PHY, disables the LDB helper, unprepares clocks, disables the companion, and runtime-suspends the device.
- Runtime resume resets the LDB control register to its power-on default so subsequent mode setup starts from a disabled bridge.

## Dependencies

- Uses Linux clock, runtime PM, PHY, OF graph, syscon/regmap, and platform-driver infrastructure.
- Relies on DRM bridge, atomic state, connector display info, DRM OF LVDS helpers, and media bus format definitions.
- Depends directly on `imx-ldb-helper.h` for shared `struct ldb`, `struct ldb_channel`, LDB control bits, bridge helper callbacks, and DT parsing/registration helpers.

## Integration Points

- Device tree supplies channel child nodes, the active channel PHY named `lvds_phy`, downstream graph links, and optional `fsl,companion-ldb` for dual-link LVDS.
- The active channel's input endpoint determines `di_id`, which decides whether the LDB channel is fed by DI0 or DI1.
- Dual-link mode is validated through `drm_of_lvds_get_dual_link_pixel_order()` and requires the local channel number to match the odd/even pixel order.
- Downstream panel or bridge bus formats drive the input format selection from RGB888/RGB666 DPI into serialized LVDS mappings.

## Risks

- Probe intentionally accepts only one locally available channel; a board description exposing both local channels will fail even if the hardware has two channel structures.
- Split-link operation is sensitive to DT graph ordering, companion compatibility, companion availability, and odd/even channel numbering.
- Several runtime-PM, clock, and PHY errors are logged but not fully unwound inside mode-set/enable paths, so a partial hardware configuration may remain after failures.
- `MEDIA_BUS_FMT_FIXED` inference uses the first connector bus format and defaults to RGB888, which can hide an incomplete panel description.

## Test/Build Signals

- Build coverage requires the i.MX DRM bridge helper interfaces and the LVDS PHY configure option type to match this driver.
- Probe success is visible through `fsl,imx8qxp-ldb` platform binding, successful clock/PHY acquisition, and bridge registration.
- Runtime signals include accepted modes up to 170 MHz total or 150 MHz single-link, correct LVDS bus-format negotiation, and debug logs for companion detection or PHY validation failures.
- Functional display tests should cover single-link, split-link odd/even order, RGB666, SPWG RGB888, and JEIDA RGB888 paths.
