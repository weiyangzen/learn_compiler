# Research: sources/linux/drivers/gpu/drm/omapdrm/dss/dss.c

## Purpose

`dss.c` implements the OMAP Display Subsystem core platform driver and component master. It owns DSS register access, SoC feature tables, runtime PM context save/restore, global clock source selection, SDI helpers, DPI routing helpers, debugfs root/files, child component discovery, omapdrm platform-device creation, and registration of the DSS-related platform drivers.

## Important APIs/Data Structures

- Local `struct dss_reg`, `DSS_REG()`, `dss_read_reg()`, and `dss_write_reg()` wrap DSS register access.
- `struct dss_ops` and `struct dss_features` describe SoC-specific DPI selection, LCD clock muxing, maximum functional clock, parent clock name, ports, outputs, and clock switch fields.
- Public functions exported through `dss.h` include `dss_runtime_get/put`, clock source selectors/getters, `dss_set_fck_rate`, `dss_div_calc`, `dss_dpi_select_source`, `dss_select_hdmi_venc_clk_source`, SDI helpers, and debugfs helpers.
- Feature tables cover OMAP2, OMAP3430/3630, AM43xx, OMAP4, OMAP5, and DRA7 variants.
- `dss_component_ops` implements the component master bind/unbind that creates the `omapdrm` platform device after all child components bind.

## Control Flow

- `dss_probe()` allocates `struct dss_device`, selects SoC feature data using `soc_device_match()` or OF match data, maps DSS registers, gets clocks, sets a default FCK rate, probes video PLLs, initializes DPI/SDI ports from OF graph ports, enables runtime PM, probes hardware, creates debugfs, populates child devices, gathers components, adds child components to a component match list, and registers the component master.
- `dss_bind()` binds all child components, disables VT switching with `pm_set_vt_switch(0)`, creates an `omapdrm` platform device carrying `struct dss_pdata`, and stores it for unbind.
- `dss_remove()` reverses child population, component master registration, debugfs, runtime PM, ports, video PLLs, clocks, and allocation.
- Runtime suspend saves selected DSS registers, drops the placeholder bus throughput request, and selects pinctrl sleep state. Runtime resume restores pinctrl/default throughput and register context.
- Clock control paths update `DSS_CONTROL` and optional syscon PLL control bits to select DISPC, DSI, LCD, HDMI/VENC, and DPI sources according to SoC capabilities.

## Dependencies

- Linux platform, OF graph/platform population, component framework, runtime PM, clock, pinctrl, debugfs, regmap/syscon, regulator, DMA mask, and SoC matching APIs.
- OMAP DSS internal interfaces from `omapdss.h` and `dss.h`.
- DISPC, DPI, SDI, DSI, VENC, HDMI4, and HDMI5 platform drivers referenced through external declarations in `dss.h`.

## Integration Points

- Child DSS blocks bind under this file's component master and receive the `struct dss_device` through `dss_get_device(master)`.
- `dss_select_lcd_clk_source()` and `dss_select_dsi_clk_source()` are used by DSI; `dss_select_hdmi_venc_clk_source()` is used by HDMI.
- Debugfs files created here provide the shared `omapdss` debugfs root used by DSI and HDMI reports/dumps.
- `dss_video_pll_probe()` initializes optional video PLLs when DT exposes `pll1`/`pll2` register names and a regulator.
- `omap_dss_init()` and `omap_dss_exit()` register/unregister the full set of DSS platform drivers.

## Risks

- SoC feature tables are central: wrong outputs, ports, clock maxima, or mux callbacks can prevent entire display pipelines from binding.
- `dss_lcd_clk_mux_dra7()` returns `-EINVAL` after selecting FCK, which may be intentional/legacy but is a surprising status behavior.
- Child component matching skips `rfbi` by device-name substring and recurses through `target-module`, making probe behavior dependent on DT naming.
- Some helpers use `BUG()`/`WARN_ON()` for invalid clock/channel combinations.
- Runtime context save/restore covers only selected registers and SDI-related state; new global DSS state must be explicitly added.

## Test/Build Signals

- Build coverage comes from the base OMAP DSS/omapdrm configuration, with conditional child drivers controlled by `CONFIG_OMAP2_DSS_*` and HDMI options.
- Probe logs should show `OMAP DSS rev` and successful registration of child components and `omapdrm`.
- Runtime validation should cover runtime suspend/resume, debugfs `clk`/`dss` files, DSI/HDMI clock source changes, DPI source routing, and SDI enable/disable on applicable hardware.
