# Research: sources/linux/drivers/phy/rockchip/phy-rockchip-usbdp.c

## Purpose
This file implements the Rockchip USB3/DisplayPort combo PHY for RK3576 and RK3588 style UDPHY blocks. It provides separate generic PHY instances for DisplayPort and USB3, manages lane muxing between USB and DP, handles Type-C orientation and mode changes, and programs PMA/PCS/GRF tuning needed for link bring-up.

## Important APIs and Data Structures
The central object is `struct rk_udphy`, which holds MMIO bases, regmaps, clocks, resets, lane mapping, Type-C switch/mux state, and the two PHY handles. SoC policy lives in `struct rk_udphy_cfg`, with GRF tables, reset lists, reference-clock data, and DP drive-control tables. `struct rk_udphy_dp_tx_drv_ctrl` stores per-lane voltage/pre-emphasis programming, while `struct exynos5_usbdrd_phy_tuning`-like local reg sequences are represented with `reg_sequence` arrays and UDPHY-specific tuning tables. Public PHY hooks are split into `rk_udphy_dp_phy_ops` and `rk_udphy_usb3_phy_ops`; Type-C integration uses `typec_switch_dev` and `typec_mux_dev` callbacks.

## Control Flow
`rk_udphy_probe()` maps resources, creates PMA regmaps, parses device-tree lane configuration, initializes clocks and resets, gets initial lane/orientation state, creates DP and USB3 PHYs, registers Type-C switch/mux helpers, and publishes a custom xlate function. Shared bring-up runs through `rk_udphy_power_on()`, `rk_udphy_init()`, `rk_udphy_setup()`, reference clock programming, reset release, lane mux selection, and status polling. DP init and power-on enable DP lane ownership, trigger HPD events, configure link rate/lane count/voltage through `rk_udphy_dp_phy_configure()`, and validate requested values. USB3 init and exit claim/release USB mode and coordinate shared power state.

## Dependencies
The driver depends on generic PHY, regmap, reset, clock, OF graph/device-tree properties, PMA/PCS MMIO resources, Rockchip GRF/VO-GRF syscon fields, and optional Type-C switch/mux infrastructure. It uses polling and register sequences for PLL lock, CDR lock, and lane status checks.

## Integration Points
Consumers request PHY index 0 or 1 through `rk_udphy_phy_xlate()`. DisplayPort controllers use the DP PHY for link configuration and HPD behavior; USB controllers use the USB3 PHY. Type-C port controllers call the orientation switch and mux callbacks to select pin assignment, orientation, and USB/DP/USB+DP mux state.

## Risks
The driver coordinates several shared resources, so mismatched lane maps, Type-C state, or power reference counts can break either USB3 or DP. DP link validation rejects unsupported link rates, lane counts, and voltage/pre-emphasis combinations. Register sequence differences between RK3576 and RK3588 are high risk because they affect PLL lock and lane muxing. Missing resets, clocks, or syscon fields will make probe or resume fail.

## Test and Build Signals
Build signals include successful compilation with PHY_ROCKCHIP_USBDP, TYPEC, REGMAP, RESET, and COMMON_CLK dependencies. Runtime signals are successful probe, PMA/PCS lock polling, working USB3 enumeration, DP link training at supported rates and lane counts, Type-C orientation changes, suspend/resume through `rk_udphy_resume()`, and absence of timeout diagnostics from status checks.
