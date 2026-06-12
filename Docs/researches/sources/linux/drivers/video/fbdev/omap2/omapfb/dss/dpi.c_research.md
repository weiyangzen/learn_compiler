# Research: sources/linux/drivers/video/fbdev/omap2/omapfb/dss/dpi.c

## Purpose
This file implements the OMAP DSS DPI output driver. It registers DPI outputs with omapdss, maps device-tree DSS ports to DPI outputs, chooses a suitable display manager channel per SoC generation, and programs clocking, timings, data width, regulators, and optional PLL routing needed to drive a parallel RGB panel.

## Important APIs/Data Structures
`struct dpi_data` is the per-output state: platform device, optional `vdds_dsi` regulator, optional DSS PLL, mutex, active `omap_video_timings`, `dss_lcd_mgr_config`, data-line count, `omap_dss_device` output, and port initialization state.

The output API is `dpi_ops`, a `struct omapdss_dpi_ops` with `.connect`, `.disconnect`, `.enable`, `.disable`, timing accessors, `.check_timings`, and `.set_data_lines`. Clock search uses `struct dpi_clk_calc_ctx` plus callbacks for `dss_div_calc()`, `dispc_div_calc()`, and `dss_pll_calc()`. Platform integration is through `dpi_init_platform_driver()`, `dpi_uninit_platform_driver()`, `dpi_init_port()`, and `dpi_uninit_port()`.

## Control Flow
Non-DT probing registers a component whose bind path allocates `dpi_data`, initializes the lock, and registers a default `dpi.0` output. DT port initialization allocates one `dpi_data` per port, reads the endpoint `data-lines` property, selects the output name and channel from the port number, and registers the output.

Connect lazily obtains the regulator when the SoC feature table says DPI uses `VDDS_DSI`, initializes or verifies a usable PLL, connects the hardcoded display manager for the output channel, and attaches the downstream panel device. Enable validates regulator and manager state, enables the regulator if needed, runtime-resumes DISPC, selects the DPI source mux, enables the optional PLL, calculates and applies the pixel clock, programs manager timings and LCD config, waits briefly, and enables the manager. Disable reverses manager enablement, PLL source selection, DISPC runtime usage, and regulator state.

Clock setup first prefers a DSI/video PLL when `dpi_get_pll()` returns one for the selected channel. Otherwise it searches DSS functional clock rates directly. The PLL path programs the PLL, switches the LCD clock source to the PLL HSDIV output, and stores DISPC clock dividers; the DSS path sets the DSS fck rate and stores DISPC dividers. Timing checks run the same calculation and update the requested pixel clock to the achievable value.

## Dependencies
The file depends on the OMAP DSS core declarations in `dss.h`, SoC feature queries in `dss_features.h`, omapfb DSS public types from `<video/omapfb_dss.h>`, DISPC manager/clock APIs, the regulator framework, Linux component framework, clock framework, and OF graph helpers.

## Integration Points
DPI is initialized from the DSS core port scanner in `dss.c` via `dpi_init_port()` and can also exist as the `omapdss_dpi` platform driver. It registers `OMAP_DSS_OUTPUT_DPI` outputs consumed by panel drivers through omapdss connect/disconnect operations. It relies on `dss_dpi_select_source()` for SoC-specific DPI muxing and on `dss_pll_find()` to use DSI or video PLLs named `dsi0`, `dsi1`, `video0`, and `video1`.

## Risks
The channel selection is deliberately hardcoded by SoC version and port number, so unusual board routing may not be representable. High pixel clocks skip odd dividers to avoid duty-cycle problems, reducing valid clock solutions. DT port setup returns success if there is no endpoint, but `dpi_uninit_port()` assumes `port->data` is valid; callers must only uninit initialized ports. Missing `data-lines` fails DT initialization. Source snapshots with syntax anomalies in shared files will prevent this driver from building even if DPI logic is unchanged.

## Test and Build Signals
Build with `CONFIG_FB_OMAP2_DSS_DPI`, OF graph support, regulators, and component framework enabled. Compile-time signals should catch missing DSS/DISPC/PLL symbols. Runtime checks should cover DT `data-lines` parsing, output registration for ports 0-2, connect/disconnect error unwinding, regulator enable/disable balance on SoCs with `FEAT_DPI_USES_VDDS_DSI`, exact and inexact pixel-clock requests, DRA7 video PLL mux selection, and enable/disable cycles with DISPC runtime PM.
