# Research: sources/linux/drivers/gpu/drm/meson/meson_dw_mipi_dsi.c

## Purpose

This file implements the Meson wrapper around the Synopsys DesignWare MIPI DSI host. It initializes the Meson DSI TOP block, manages clocks/resets, configures the external D-PHY through the Linux PHY API, and supplies host and PHY callbacks to the generic `dw_mipi_dsi` bridge.

## Important APIs/Data Structures

- `struct meson_dw_mipi_dsi` stores TOP MMIO, `phy`, D-PHY options, the generic `dw_mipi_dsi` handle, attached `mipi_dsi_device`, current display mode, bit/pixel clocks, and TOP reset.
- `meson_dw_mipi_dsi_phy_ops` implements generic DSI PHY callbacks: initialize clocks and format registers, power on/off the D-PHY, calculate lane Mbps, supply timing values, and report escape clock.
- `meson_dw_mipi_dsi_host_ops` handles DSI peripheral attach/detach and PHY lifetime.
- `meson_dw_mipi_dsi_platform_driver` binds `amlogic,meson-g12a-dw-mipi-dsi`.

## Control Flow

Probe allocates state, maps the TOP/DWC register range, gets the named `dphy`, gets already-enabled `bit` and `px` clocks, toggles the TOP reset, fills `dw_mipi_dsi_plat_data`, and calls `dw_mipi_dsi_probe`. When a panel or bridge attaches, `meson_dw_mipi_dsi_host_attach` validates RGB666/RGB888, initializes the PHY, and resets/enables the Meson TOP block. During mode setup, `dw_mipi_dsi_get_lane_mbps` derives D-PHY timings from mode clock, bits per pixel, and lane count. `dw_mipi_dsi_phy_init` sets the bit clock to the requested HS rate, makes it exclusive, reprograms the pixel clock, writes DPI/VENC color format selection, and calls `phy_configure`. Power off disables the PHY and releases bit-clock exclusivity.

## Dependencies

The file uses Linux `clk`, `reset`, `phy`, `bitfield`, OF platform matching, DRM MIPI DSI helpers, `drm/bridge/dw_mipi_dsi.h`, `video/mipi_display.h`, and Meson headers for TOP register names and VENC color widths.

## Integration Points

It is the bridge found by `meson_encoder_dsi.c` through OF graph port 2. The DSI encoder configures ENCL timing and gamma, while this file configures the host controller and D-PHY link. The pixel clock is tied to the selected DRM mode; the bit clock is derived from MIPI D-PHY calculations.

## Risks

Only RGB888 and RGB666 formats are accepted. Timing constants are keyed to a few `hdisplay` values and otherwise fall back to one default set, so new panels may need empirical adjustment. Error handling after `clk_rate_exclusive_get` can return without releasing exclusivity if later pixel-clock setup fails. A comment notes early GP0 clock lock failures mapped from `-EIO` to probe deferral.

## Test/Build Signals

Build requires the generic DW MIPI DSI bridge, MIPI DSI DRM helpers, and PHY support. Runtime validation should cover DSI panel attach/detach, RGB666/RGB888 panels, lane-rate calculation, pixel-clock changes, PHY power sequencing, and probe deferral when clocks or panel bridges are not yet ready.
