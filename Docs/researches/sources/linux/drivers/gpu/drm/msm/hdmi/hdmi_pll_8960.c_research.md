# Research: sources/linux/drivers/gpu/drm/msm/hdmi/hdmi_pll_8960.c

## Purpose
Registers and programs the HDMI PLL clock for 8960-generation HDMI PHY hardware using a fixed table of known pixel clock configurations.

## Important APIs and Data Structures
`struct hdmi_pll_8960` stores the platform device, `clk_hw`, MMIO base, and cached pixel clock. `struct pll_rate` maps a supported rate to up to 32 register/value pairs. `freqtbl` is sorted from highest to lowest supported rates. Public integration is `msm_hdmi_pll_8960_init()`, which registers `hdmi_pll` as a CCF provider.

## Control Flow
`hdmi_pll_determine_rate()` snaps requests to the first table rate not below the requested range selected by `find_rate()`. `hdmi_pll_set_rate()` writes the selected register table and caches the requested rate. `hdmi_pll_enable()` asserts/deasserts PLL and PHY software reset, powers up the PHY and PLL, then polls lock with retries and reset pulses. `hdmi_pll_disable()` clears PHY/PLL power bits. Init verifies table ordering, maps `hdmi_pll`, registers the clock, and adds the OF provider.

## Dependencies
Depends on CCF, MMIO resource `hdmi_pll`, `hdmi.h` 8960 PHY/PLL register definitions, delay/barrier helpers, and `platform_get_drvdata()` returning the common `struct hdmi_phy`.

## Integration Points
Called by common `hdmi_phy.c` for `MSM_HDMI_PHY_8960`. The HDMI controller consumes the registered `hdmi_pll` clock as part of mode programming. The enable path also writes PHY registers, so it is coupled to the 8960 PHY instance.

## Risks
Only rates present in `freqtbl` are truly programmed; nearby requests are rounded by table selection. The lock loop returns success even if the retry loop exits without lock, because it does not convert final lock failure to an error. Register sequences are fixed and mode-specific. The table-order sanity check is load-bearing for `find_rate()` behavior.

## Test and Build Signals
Build requires 8960 PLL register macros and CCF. Runtime validation should cover all table rates used by CEA modes, rate rounding behavior, PLL lock polling, disable/enable cycles, and missing `hdmi_pll` MMIO resource errors.
