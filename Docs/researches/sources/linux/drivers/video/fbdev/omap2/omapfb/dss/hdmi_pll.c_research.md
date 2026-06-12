# Research: sources/linux/drivers/video/fbdev/omap2/omapfb/dss/hdmi_pll.c

## Purpose
This file implements HDMI-specific DSS PLL support. It maps the HDMI PLL register block, computes HDMI TMDS clock PLL parameters, registers a `struct dss_pll`, powers the PLL through the HDMI wrapper, and dumps PLL registers.

## Important APIs/data structures
Public APIs are `hdmi_pll_dump()`, `hdmi_pll_compute()`, `hdmi_pll_init()`, and `hdmi_pll_uninit()`. Internal data includes OMAP4 and OMAP5 `struct dss_pll_hw` capability tables and `dss_pll_ops` with enable, disable, and type-B config writer callbacks. `struct hdmi_pll_data` wraps `struct dss_pll`, base address, and wrapper pointer.

## Control flow
`hdmi_pll_init()` stores the WP pointer, maps `"pll"`, initializes PLL metadata from `sys_clk` and SoC version, selects the hardware limits, and registers the PLL. `hdmi_pll_compute()` takes target TMDS pixel rate, multiplies by 10 for bit clock, derives input divider `n`, DCO divider `m2`, multiplier `m`, fractional multiplier `mf`, sigma-delta `sd`, and output clocks. Enable turns on the DSS HDMI PLL control bit and requests `HDMI_PLLPWRCMD_BOTHON_ALLCLKS`; disable powers it off and clears the DSS control bit.

## Dependencies
The file depends on `dss.h`, `hdmi.h`, Linux clock/platform I/O, and the generic PLL helpers in `pll.c`. It calls `hdmi_wp_set_pll_pwr()` from `hdmi_wp.c` and `dss_ctrl_pll_enable()` from the DSS core.

## Integration points
`hdmi5.c` initializes this block during bind, computes and applies PLL settings during HDMI power-on, and disables it on power-off. `dss_pll_set_config()` from `pll.c` invokes `dss_pll_write_config_type_b()` using parameters from `hdmi_pll_compute()`.

## Risks
PLL computation assumes target TMDS is valid and does not search alternatives; bad pixel clocks can produce out-of-range values that only fail later during PLL programming. The helper name `dsi_init_pll_data()` is misleading in HDMI code. Variant selection is tied to `omapdss_get_version()`, and unsupported versions return `-ENODEV`. Enable/disable relies on WP power status polling.

## Test/build signals
Build requires generic DSS PLL symbols and HDMI wrapper symbols. Runtime signals include successful `"pll"` ioremap, `sys_clk` acquisition, `dss_pll_register()` success, PLL lock during `dss_pll_set_config()`, stable HDMI pixel output, and readable PLL debugfs dumps. Failure logs include inability to map PLLCTRL, get `sys_clk`, or initialize HDMI PLL.
