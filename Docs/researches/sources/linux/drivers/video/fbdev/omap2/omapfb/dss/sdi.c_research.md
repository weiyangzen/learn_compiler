# Research: sources/linux/drivers/video/fbdev/omap2/omapfb/dss/sdi.c

## Purpose
This file implements the OMAP SDI output driver. It registers an SDI `omap_dss_device`, connects it to an LCD manager, computes display clocks, configures LCD manager settings for SDI, controls the SDI regulator and DSS SDI block, and supports DT port initialization.

## Important APIs/data structures
Public entry points are `sdi_init_platform_driver()`, `sdi_uninit_platform_driver()`, `sdi_init_port()`, and `sdi_uninit_port()`. The internal singleton `sdi` stores platform device, regulator, manager config, timings, datapair count, output device, and port-init state. `struct sdi_clk_calc_ctx` carries pixel-clock search bounds, selected DSS fclk, and DISPC clock divisors. `struct omapdss_sdi_ops sdi_ops` exposes connect, disconnect, enable, disable, timing, and datapair callbacks.

## Control flow
Driver probe adds a component; bind stores `pdev` and registers the SDI output. `sdi_init_port()` can also initialize from a DT port by reading endpoint `datapairs`. Connect initializes the `vdds_sdi` regulator, retrieves the LCD manager, connects manager/output, and links the downstream display. Enable validates manager presence, enables regulator and DISPC runtime, sets SDI timing edge requirements, searches for usable fclk/DISPC divisors while widening pixel-clock tolerance, updates requested pixel clock if exact match is unavailable, applies timings and LCD config, writes clock divisors early for pck-free, initializes/enables the DSS SDI block, delays, and enables the manager. Disable reverses manager, SDI block, runtime, and regulator state.

## Dependencies
The file depends on `dss.h`, Linux component/platform/regulator/OF graph APIs, DISPC clock helpers, DSS clock helpers, and output/manager APIs from `output.c`.

## Integration points
It registers output `sdi.0` with `OMAP_DSS_OUTPUT_SDI`, display type `OMAP_DISPLAY_TYPE_SDI`, channel `OMAP_DSS_CHANNEL_LCD`, and port 1 on OMAP3. Display drivers connect through `sdi_ops`; manager configuration is applied through `dss_mgr_set_lcd_config()` and `dss_mgr_enable()`.

## Risks
The driver uses a global singleton and supports only one SDI instance. Clock search may adjust `timings->pixelclock`, which can surprise callers expecting the requested value. Enable must write DISPC divisors before normal manager enable due to SDI pck-free PLL requirements. Regulator acquisition can defer probe. `sdi_init_port()` and component bind both can register output depending on platform path, guarded only by `port_initialized` for uninit.

## Test/build signals
Build requires OMAP DSS SDI helpers and component framework. Runtime signals include successful output registration, `vdds_sdi` regulator acquisition, valid `datapairs` parsing, successful pixel-clock divisor search, SDI block enable, manager enable, and visible SDI output. Error signals include missing manager, invalid timings with zero pixel clock, regulator/runtime failures, and clock calculation failure.
