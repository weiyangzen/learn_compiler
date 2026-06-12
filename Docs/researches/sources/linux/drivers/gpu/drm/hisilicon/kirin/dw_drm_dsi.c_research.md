# Research: sources/linux/drivers/gpu/drm/hisilicon/kirin/dw_drm_dsi.c

## Purpose
- Implements the HiSilicon/Kirin DesignWare MIPI DSI host controller driver.
- Provides DSI PHY PLL/timing calculation, DSI host attach/detach, DRM encoder setup, bridge attachment, component binding, and platform probe/remove.

## Important APIs/Data Structures
- `struct mipi_phy_params` stores computed D-PHY timing, PLL, lane-byte-clock, and divider settings.
- `struct dsi_hw_ctx`, `struct dw_dsi`, and `struct dsi_data` hold MMIO/clock resources, DRM encoder/host state, current mode, lane format, mode flags, and enable state.
- PHY helpers include `dsi_calc_phy_rate()`, `dsi_get_phy_params()`, `dsi_phy_tst_set()`, `dsi_set_phy_timer()`, and `dsi_set_mipi_phy()`.
- Video helpers include `dsi_set_mode_timing()`, `dsi_set_video_mode()`, and `dsi_mipi_init()`.
- DRM/MIPI integration uses encoder helpers, `mipi_dsi_host_ops`, component ops, `dsi_bridge_init()`, and platform driver callbacks.

## Control Flow
- Platform probe allocates `dsi_data`, maps MMIO, gets `pclk`, stores driver data, and registers a MIPI DSI host.
- DSI device attach validates 1-4 lanes, copies lane/format/flags from the peripheral, and adds the DSI device as a component; detach removes the component.
- Component bind initializes a DSI encoder, computes possible CRTCs from OF graph, and attaches the downstream panel/bridge from port 1.
- Encoder enable prepares the pixel clock, calculates D-PHY parameters from adjusted mode clock/bpp/lane count, resets the core, programs PHY, writes video timing/mode registers, and powers the core up.
- Encoder mode validation runs the CRTC `mode_fixup` path, then checks that the computed lane byte clock has the expected denominator relationship to the adjusted pixel clock.

## Dependencies
- Depends on platform devices, clocks, component framework, OF graph, DRM encoder/bridge helpers, MIPI DSI host APIs, and register definitions from `dw_dsi_reg.h`.
- Uses DRM mode helpers and DSI pixel-format-to-bpp conversion.

## Integration Points
- Built alongside `kirin-drm`; the master driver binds it through component matching from the display controller's OF graph.
- The DSI encoder feeds a downstream bridge or panel discovered with `drm_of_find_panel_or_bridge()`.
- Its mode validation depends on the ADE CRTC helper's mode-fixup behavior.

## Risks
- PHY PLL calculation is intricate integer arithmetic; off-by-one or rounding errors can make valid modes fail or create unstable lane rates.
- The driver currently defaults color coding to RGB888 and has TODO coverage for other formats.
- Enable/disable sequencing is clock and reset sensitive; failure after `clk_prepare_enable()` must avoid leaving hardware partially powered.
- DSI component addition is deferred until a peripheral attaches, so probe order and device-tree graph correctness are critical.

## Test/Build Signals
- Build verifies DRM bridge, MIPI DSI, component, and clock API use.
- Runtime validation includes DSI host registration, peripheral attach, bridge bind, mode validation, pclk enable/disable, PHY lock/stop-state messages, and panel scanout.
