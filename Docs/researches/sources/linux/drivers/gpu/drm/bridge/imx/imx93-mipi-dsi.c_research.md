# Research: sources/linux/drivers/gpu/drm/bridge/imx/imx93-mipi-dsi.c

## Purpose

This file implements the i.MX93 MIPI DSI host wrapper around the Synopsys DesignWare MIPI DSI bridge. It supplies SoC-specific DPHY PLL programming, display mux color mapping, lane-rate calculation, mode validation/fixup, and host/PHY callbacks for the common `dw_mipi_dsi` driver.

## Important APIs/Data Structures

- `struct imx93_dsi` stores device state, media block syscon regmap, pixel/config/reference clocks, the `dw_mipi_dsi` instance, platform data, cached PHY configuration, reference clock rate, and attached DSI pixel format.
- `struct dphy_pll_cfg`, `struct dphy_pll_vco_prop`, and `struct dphy_pll_hsfreqrange` represent PLL divider choices and databook lookup tables.
- `imx93_dsi_phy_ops` provides DPHY `init`, `power_off`, `get_lane_mbps`, and `get_timing` callbacks to the DW DSI core.
- `imx93_dsi_host_ops` records the attached MIPI DSI device format.
- Register fields under `DSI_REG`, `DSI_WRITE_REG0`, `DSI_WRITE_REG1`, and `DISPLAY_MUX` program PLL controls and LCDIF-to-DSI color conversion.

## Control Flow

- Probe gets the media block regmap from `fsl,media-blk-ctrl`, obtains `pix`, `phy_cfg`, and `phy_ref` clocks, validates the reference clock range, fills `dw_mipi_dsi_plat_data`, and calls `dw_mipi_dsi_probe()`.
- Mode validation checks pixel-clock roundability when the chain ends in a detectable EDID bridge, then derives default MIPI DPHY options and verifies a valid PLL divider solution for the requested lane rate.
- Mode fixup rounds the pixel clock through `clk_round_rate()` and writes the adjusted mode clock.
- `get_lane_mbps` calculates default DPHY parameters from mode clock, bits per pixel, and lane count; it returns the high-speed lane rate in Mbps and caches the full PHY configuration.
- PHY init programs the display mux according to RGB888, RGB666, packed RGB666, or RGB565, enables the config clock, clears PLL registers, computes M/N/frequency-range/VCO/charge-pump values, enables the reference clock, pulses `UPDATE_PLL`, and leaves the PLL ready for DW DSI use.
- PHY power-off clears PLL registers, disables the reference clock, and disables the config clock.

## Dependencies

- Depends on the DRM DesignWare MIPI DSI bridge API, DRM MIPI DSI helpers, DRM mode helpers, and media bus formats.
- Uses Linux clock, syscon/regmap, math helpers, MIPI DPHY option helpers, and platform-driver infrastructure.
- PLL constants and timing tables are derived from the DPHY databook comments embedded in this file.

## Integration Points

- The common DW MIPI DSI bridge calls this file through `dw_mipi_dsi_plat_data` callbacks for mode validation, mode fixup, input bus-format selection, PHY operations, and host attach.
- Device tree provides the media block control phandle and three required clocks.
- Downstream bridge capabilities influence mode validation through the final bridge's detect and EDID operations.
- Input bus-format negotiation maps fixed/RGB888/RGB666 outputs to RGB888 input, while RGB565 remains RGB565.

## Risks

- PLL programming is sensitive to reference clock rate, M/N limits, lane count, pixel format bpp, and data-rate bounds from 80 Mbps to 2.5 Gbps.
- `dphy_pll_get_cfgclkrange()` assumes the config clock produces a databook-valid range value; invalid clock rates may produce bad register fields without an explicit local range check.
- Display mux mapping defaults to zero if an unexpected DSI format reaches PHY init.
- Mode validation only applies pixel-clock tolerance when the final bridge supports both detect and EDID; fixed panels may rely more heavily on later hardware behavior.

## Test/Build Signals

- Build signal is successful integration with `dw_mipi_dsi_probe()` and the platform compatible `fsl,imx93-mipi-dsi`.
- Probe signal is valid media block regmap lookup, clock acquisition, reference clock range acceptance, and DW DSI probe success.
- Runtime signals include accepted mode validation, adjusted pixel clock logs, lane Mbps selection, and successful DPHY timing lookup.
- Display tests should cover RGB888, RGB666, packed RGB666, RGB565, multiple lane counts, low/high lane rates, and suspend/remove through `dw_mipi_dsi_remove()`.
