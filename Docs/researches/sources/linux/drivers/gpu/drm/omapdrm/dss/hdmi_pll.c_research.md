# Research: sources/linux/drivers/gpu/drm/omapdrm/dss/hdmi_pll.c

## Purpose
This file adapts the shared DSS PLL framework to the HDMI PLL hardware. It registers an HDMI `dss_pll`, maps HDMI PLL registers, provides OMAP4/OMAP5 Type-B PLL hardware limits, powers the PLL through the HDMI wrapper, and exposes debug register dumps.

## Important APIs/Data Structures
Public APIs are `hdmi_pll_dump()`, `hdmi_pll_init()`, and `hdmi_pll_uninit()`. The key data structures are `struct hdmi_pll_data`, embedded `struct dss_pll`, `struct hdmi_wp_data`, `struct dss_pll_ops hdmi_pll_ops`, and SoC-specific `struct dss_pll_hw` instances for OMAP4 and OMAP5 HDMI PLL constraints.

## Control Flow
`hdmi_pll_init()` stores the platform device and wrapper pointer, maps the `pll` resource, initializes PLL metadata through `hdmi_init_pll_data()`, and registers it with the DSS PLL registry. Enabling prepares runtime PM, enables the DSS PLL control bit, and requests `HDMI_PLLPWRCMD_BOTHON_ALLCLKS` through the wrapper. Disabling powers the wrapper PLL off, clears the DSS control bit, and releases runtime PM. Configuration is delegated to `dss_pll_write_config_type_b()`.

## Dependencies
It depends on Linux clock, runtime PM, platform resource mapping, `seq_file`, `omapdss.h`, `dss.h`, `hdmi.h`, wrapper power helpers in `hdmi_wp.c`, and generic PLL helpers in `pll.c`.

## Integration Points
Top-level HDMI drivers call `hdmi_pll_init()` on component bind and `hdmi_pll_uninit()` on unbind. HDMI power-on code calculates clock info with `dss_pll_calc_b()`, then calls `dss_pll_enable()` and `dss_pll_set_config()`, which route back to these ops. Debugfs HDMI dumps call `hdmi_pll_dump()`.

## Risks
Enable has a PM warning path but does not unwind runtime PM if wrapper PLL power-on fails inside `hdmi_pll_enable()`. PLL limits differ between OMAP4 and OMAP5; selecting by wrapper version must remain correct. Type-B clock calculation/programming must match the HDMI wrapper and PHY expected bit clocks.

## Test/Build Signals
Build signals include successful registration with the DSS PLL framework. Runtime signals include successful PLL lock during HDMI enable, correct pixel/TMDS clocks, clean disable without PM imbalance warnings, and useful PLL register dumps.
