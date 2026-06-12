# Research: sources/linux/drivers/video/fbdev/omap2/omapfb/dss/dss.c

## Purpose
This file implements the core OMAP DSS hardware driver and component master. It maps the DSS register block, manages DSS clocks and clock-source muxes, initializes SoC-specific DSS feature hooks, handles DSS runtime PM context save/restore, initializes DT output ports, probes video PLLs, binds child components, and exposes shared helpers for DPI, DSI, HDMI, VENC, SDI, DISPC, and debugfs users.

## Important APIs/Data Structures
The file-local `dss` singleton stores the platform device, register base, optional syscon PLL control regmap, clocks, cached clock data, active DSI/DISPC/LCD clock source selections, saved register context, selected SoC feature table, and video PLL handles. `struct dss_features` in this file is distinct from `dss_features.c`; it describes DSS fck divider limits, parent clock, port list, and the SoC-specific DPI source-selection callback.

Important public helpers include `omapdss_is_initialized()`, `dss_runtime_get()`, `dss_runtime_put()`, `dss_div_calc()`, `dss_set_fck_rate()`, `dss_get_dispc_clk_rate()`, `dss_select_dsi_clk_source()`, `dss_select_lcd_clk_source()`, `dss_dpi_select_source()`, HDMI/VENC selection helpers, SDI helpers, `dss_ctrl_pll_enable()`, `dss_ctrl_pll_set_control_mux()`, and platform driver init/uninit.

## Control Flow
Probe registers the DSS device as a component master and matches all child devices except RFBI. Bind selects the feature table for the current omapdss version, maps DSS registers, obtains clocks, programs a default fck, probes optional video PLL resources and syscon PLL controls, initializes DT ports by dispatching to DPI or SDI setup according to the per-SoC port table, enables runtime PM, reads revision, initializes default clock-source state, binds all child components, creates debugfs, disables VT switch handling, and marks omapdss initialized.

Clock selection writes DSS_CONTROL fields differently depending on SoC features. OMAP2/3 share DISPC and LCD clock source selection; newer SoCs have per-LCD selectors. `dss_div_calc()` walks possible DSS fck divisors using either a parent-clock model or direct `clk_round_rate()`, calling a caller-supplied predicate to accept a solution. Runtime suspend saves key DSS registers, drops bus throughput, and selects pinctrl sleep state; resume restores pinctrl, requests high throughput, and restores saved context.

Unbind clears initialization state, unbinds children, unregisters video PLLs, uninitializes ports, disables runtime PM, and releases parent clocks. Port uninit mirrors DT port scanning and calls the corresponding output uninitializer.

## Dependencies
This file depends on Linux platform, clock, PM runtime, component, OF graph, syscon/regmap, regulator, pinctrl, and suspend APIs. Internally it depends on `dss.h` declarations and `dss_features.h` SoC capability queries. It calls into DPI, SDI, DISPC, DSI, VENC, HDMI, manager, debugfs, and PLL helpers declared in `dss.h`.

## Integration Points
DSS is the component master for omapdss child devices. It provides shared clock, mux, runtime, SDI, HDMI/VENC, and PLL control services to the output drivers in this group. DT DSS ports feed DPI/SDI output creation. Video PLLs registered here are used by DPI on DRA7 and by other display paths through the common PLL registry.

## Risks
Most state is stored in a singleton, so multiple DSS instances are not supported. Several mux functions use `BUG()` or `BUG_ON()` for invalid enum combinations. Port scanning defaults missing `reg` to 0 and skips out-of-range ports, which can hide DT mistakes. Source snapshots show duplicated lines such as repeated `dss_sdi_init`/`dss_set_dac_pwrdn_bgz` declarations and a repeated `of_property_read_u32()` in uninit; if present literally, these are build or review signals. Error unwinding must keep PLL, clock, PM, and port initialization balanced.

## Test and Build Signals
Build with component framework, OF graph, runtime PM, pinctrl, syscon/regmap, clock, regulator, and enabled child output drivers. Runtime signals include successful component master bind, revision print, debugfs `dss` dump, correct default fck selection, DPI source selection on each supported SoC family, video PLL probe with `pll1`/`pll2`, port init/uninit from DT, runtime suspend/resume context preservation, and clean unbind without clock or PM leaks.
