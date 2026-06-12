# Research: sources/linux/drivers/gpu/drm/omapdrm/dss/video-pll.c

## Purpose
This file adapts DRA7 video PLL hardware to the shared DSS PLL framework. It maps PLL and clock-control resources, manages SCP clock and PLL power bits, registers Type-A PLLs, and provides init/uninit helpers for video PLL instances.

## Important APIs/Data Structures
`struct dss_video_pll` wraps a `struct dss_pll`, the device pointer, and `clkctrl_base`. Public APIs are `dss_video_pll_init()` and `dss_video_pll_uninit()`. Internal ops include `dss_video_pll_enable()` and `dss_video_pll_disable()`, backed by `struct dss_pll_ops dss_pll_ops`. `dss_dra7_video_pll_hw` declares Type-A limits, HSDIV bit positions, refsel support, and errata i886/i932 handling.

## Control Flow
Initialization maps `pll1`/`pll2` and `pll1_clkctrl`/`pll2_clkctrl`, gets `video1_clk` or `video2_clk`, allocates the wrapper, fills PLL metadata (`video0`/`video1`, IDs, clkin, regulator, base, hardware constraints, ops), and registers the PLL. Enable gets DSS runtime PM, enables the DSS PLL control bit, enables SCP clock, waits for reset done, and powers on the PLL with a fixed delay because DRA7 power status is unreliable. Disable powers down the PLL, disables SCP clock/control bit, and releases DSS runtime PM.

## Dependencies
It depends on Linux clock, delay, platform resource, scheduler/MMIO APIs, `omapdss.h`, `dss.h`, and shared PLL helpers in `pll.c`. It also consumes an optional regulator passed by its caller.

## Integration Points
DSS initialization code can call `dss_video_pll_init()` for DRA7 video PLLs, after which other display clock code can find them by name/source through the shared PLL registry. Configuration uses `dss_pll_write_config_type_a()` from `pll.c`.

## Risks
DRA7 status quirks force a fixed power-on delay, making timing assumptions hardware-specific. Errata flags in the hardware descriptor alter shared PLL programming behavior. Resource names are indexed arrays and must match platform data/DT resources. Runtime PM and SCP clock unwinding must stay balanced on reset-done failure.

## Test/Build Signals
Build signals are successful compilation with DRA7 DSS resources and PLL framework. Runtime signals include successful mapping of PLL/clkctrl resources, video PLL lock via Type-A programming, no reset timeout, and stable display clocks from `video0` or `video1`.
