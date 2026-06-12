# Research: sources/linux/drivers/video/fbdev/omap2/omapfb/dss/video-pll.c

## Purpose
This file implements DRA7 video PLL instances on top of the generic DSS PLL layer. It maps per-PLL control and clock-control resources, manages DSS runtime and PLL power/SCP clock bits, registers the PLL, and unregisters it during teardown.

## Important APIs/data structures
Public APIs are `dss_video_pll_init()` and `dss_video_pll_uninit()`. Internal `struct dss_video_pll` embeds `struct dss_pll` and stores the device and `clkctrl_base`. `dss_dra7_video_pll_hw` describes type-A hardware limits, bitfields, and refsel support. `dss_pll_ops` provides enable, disable, and type-A config writer callbacks.

## Control flow
`dss_video_pll_init()` maps `pll1`/`pll2` and `pll1_clkctrl`/`pll2_clkctrl`, gets `video1_clk`/`video2_clk`, allocates `struct dss_video_pll`, fills generic PLL metadata, and registers it. Enable obtains DSS runtime, enables DSS PLL control, enables the SCP clock, waits for reset done, and powers the PLL on with a fixed delay. Disable powers off, disables SCP clock, clears DSS PLL control, and drops runtime PM.

## Dependencies
The file depends on `dss.h`, `dss_features.h`, Linux clocks/platform I/O/delay, and generic PLL helpers from `pll.c`. It uses an optional regulator passed by the caller and delegates configuration to `dss_pll_write_config_type_a()`.

## Integration points
DRA7 DSS setup can create video PLLs for display clock generation. Once registered, other DSS code can find or configure them through the generic PLL registry. The file coordinates with DSS runtime PM and DSS control registers before direct PLL programming.

## Risks
The `id` argument indexes fixed two-element resource-name arrays and must be 0 or 1. DRA7 PLL power status is documented here as unreliable, so enable uses a fixed 1 ms delay rather than status polling. Resource names must match platform data/DT. Errors after registration are minimal because devm allocation/mapping owns most resources.

## Test/build signals
Build requires generic DSS PLL symbols. Runtime signals include successful mapping of PLL and clock-control resources, video clock acquisition, `dss_pll_register()` success, reset-done wait, and functional display clocks from `video0`/`video1`. Errors include failed ioremap of PLL/clkctrl and missing video PLL clkin.
