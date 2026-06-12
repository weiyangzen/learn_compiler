# Research: sources/linux/drivers/gpu/drm/msm/hdmi/hdmi_phy_8998.c

## Purpose
Implements the HDMI PHY/PLL clock provider for Qualcomm 8998-generation HDMI hardware. It is similar in role to the 8996 driver but uses 8998-specific QSERDES register names, divider selection constraints, and lane drive tables.

## Important APIs and Data Structures
`struct hdmi_pll_8998` stores the platform device, `clk_hw`, cached rate, common PLL MMIO, and four TX-lane MMIO bases. `struct hdmi_8998_phy_pll_reg_cfg` carries computed common and per-lane register settings. `struct hdmi_8998_post_divider` stores the chosen VCO frequency, HS divider, VCO ratio, TX band, and half-rate mode. Public exports are `msm_hdmi_pll_8998_init()` and `const struct hdmi_phy_cfg msm_hdmi_phy_8998_cfg`.

## Control Flow
`hdmi_8998_pll_set_clk_rate()` calculates divider and lane settings, powers down/up the PHY, writes QSERDES common registers, programs four lane blocks, sets PHY mode, primes lane config, flushes with `wmb()`, and caches the requested rate. `prepare` toggles PHY config, polls PLL lock, switches lane configs to enabled values, waits for PHY ready, and restarts retiming. `determine_rate` clamps requests to 25-600 MHz, `recalc_rate` returns the cached rate, and `unprepare` powers down the PHY. Init maps common and TX-lane MMIO resources, registers `hdmipll`, and adds an OF clock provider.

## Dependencies
Depends on CCF, platform resources named `hdmi_pll` and `hdmi_tx_l0` through `hdmi_tx_l3`, `hdmi.h` 8998 register definitions, delay helpers, and the common PHY driver storing `struct hdmi_phy` as platform data.

## Integration Points
The common PHY driver dispatches to this file for `MSM_HDMI_PHY_8998` and exposes resources named `vddio`, `vcca`, `iface`, `ref`, and `xo`. HDMI modesetting uses the `hdmipll` clock for pixel-rate programming.

## Risks
Post-divider selection includes threshold constraints derived from compare timing; small math changes can make valid rates fail. `recalc_rate()` uses cached rate rather than hardware readback, so it is only as accurate as prior set-rate success. Lock and ready polling use fixed retry counts. Lane configuration differs by bit-clock threshold and can affect signal quality. Init fails hard if any TX lane MMIO resource is missing.

## Test and Build Signals
Build requires 8998 HDMI register coverage and CCF. Runtime tests should cover probe, clock provider registration, rate clamping, modes across 25-600 MHz, lock/ready polling, and transitions over the 750 MHz, 1.5 GHz, and 3.4 GHz bit-clock thresholds.
