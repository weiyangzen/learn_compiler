# Research: sources/linux/drivers/gpu/drm/stm/dw_mipi_dsi-stm.c

## Purpose
`dw_mipi_dsi-stm.c` implements STM-specific glue around the Synopsys DesignWare MIPI DSI host. It controls wrapper registers, exposes the DSI PHY byte clock, computes PLL settings, validates modes against DSI lane constraints, and registers the generic `dw_mipi_dsi` bridge/host.

## Important APIs/Data Structures
`struct dw_mipi_dsi_stm` stores MMIO base, clocks, regulator, DesignWare DSI pointer, platform data, hardware version, and lane rate bounds. The file defines `dw_mipi_dsi_stm_phy_ops` for init, power on/off, lane Mbps calculation, and D-PHY timing. It also defines clock ops for `ck_dsi_phy`, including enable/disable, rate recalculation, determine-rate, and set-rate. Register helpers `dsi_read()`, `dsi_write()`, `dsi_set()`, `dsi_clear()`, and `dsi_update_bits()` isolate MMIO access.

## Control Flow
Probe allocates state, maps registers, gets clocks/regulator resources, reads hardware version, registers the PHY clock provider, and attaches the DesignWare DSI using STM platform data. Clock rate setting computes IDF/NDIV/ODF values, writes PLL fields, and programs unit interval timing. `dw_mipi_dsi_get_lane_mbps()` computes the lane rate from mode clock, bits-per-pixel, lane count, and burst overhead, clamps to supported bounds, sets the PHY clock rate, selects video mode, and configures color muxing. Mode validation repeats the bandwidth calculation and, for non-burst modes, checks pixel-clock tolerance and horizontal blanking space for LP transitions.

## Dependencies
The file depends on the common clock framework, regulators, platform devices, runtime PM, `readl_poll_timeout_atomic()`, MIPI DSI format helpers, and the DRM DesignWare MIPI DSI bridge API.

## Integration Points
The OF compatible is `"st,stm32-dsi"`. The registered `ck_dsi_phy` clock can be referenced by device tree consumers. The bridge integrates into the LTDC pipeline through DRM bridge attachment handled by the generic DesignWare DSI core.

## Risks
PLL search returns success even if no useful divider combination is found, relying on initialized output values and later rate results. Timeout while waiting for regulator or PLL lock logs debug messages and continues in clock enable, which may hide marginal hardware. Non-burst validation is strict about pixel-clock tolerance and porch space, so valid panels with unusual timings may be rejected.

## Test/Build Signals
Build requires `CONFIG_DRM_STM_DSI` and `CONFIG_DRM_DW_MIPI_DSI`. Runtime validation includes successful clock provider registration, DSI bridge registration, mode validation for target panel modes, PLL lock status, and working video output in burst and non-burst configurations.
