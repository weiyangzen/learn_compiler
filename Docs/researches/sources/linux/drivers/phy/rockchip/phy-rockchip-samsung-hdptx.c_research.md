# Research: sources/linux/drivers/phy/rockchip/phy-rockchip-samsung-hdptx.c

## Purpose

This file implements the Rockchip Samsung HDMI/eDP transmitter combo PHY driver for RK3576 and RK3588. It supports HDMI TMDS, HDMI FRL, and DisplayPort modes, exposes a generic PHY, and also registers a pixel clock provider backed by the PHY PLL programming.

The driver contains large static register sequences and rate tables for LCPLL/ROPLL setup, sideband/lane initialization, HDMI FRL/TMDS modes, and DP link training voltage settings.

## Important APIs/Data Structures

- `struct rk_hdptx_phy_cfg` maps SoC compatibles to valid PHY base addresses and instance count.
- `struct rk_hdptx_hdmi_cfg` tracks HDMI mode, rate, and bits per component.
- `struct rk_hdptx_phy` stores device state, regmaps, PHY id, clock/reset arrays, HDMI config, DP link rate/lane count, a clock provider `clk_hw`, `restrict_rate_change`, and `atomic_t usage_count`.
- `struct lcpll_config`, `struct ropll_config`, `struct tx_drv_ctrl`, and many `reg_sequence` arrays encode hardware programming data.
- `rk_hdptx_phy_ops` exposes `.power_on`, `.power_off`, `.set_mode`, `.configure`, and `.validate`.
- `hdptx_phy_clk_ops` exposes `.prepare`, `.unprepare`, `.recalc_rate`, `.determine_rate`, and `.set_rate`.

## Control Flow

Probe maps MMIO, validates the base address against match-data `phy_ids[]`, gets all clocks, initializes regmap, obtains APB/init/common/lane resets, gets the GRF syscon, enables runtime PM, creates and registers the PHY, sets default bus width to 8, deasserts initial resets, and registers a clock named `clk_hdmiphy_pixel0` or `clk_hdmiphy_pixel1`.

Power-on first obtains a shared consumer reference through `rk_hdptx_phy_consumer_get()`, which resumes runtime PM and performs pre-power-up/PLL common configuration for the first user. DP mode selects HDPTX DP mode in GRF, sets lane mode fields, configures DP PLL/AUX, and later `configure()` handles rate, lanes, and voltage swing/pre-emphasis updates. HDMI mode selects HDMI in GRF and applies FRL LCPLL or TMDS ROPLL mode sequences.

HDMI `configure()` validates FRL lane/rate combinations or TMDS character rates, records bpc, and restricts later clock-rate changes. DP `configure()` validates link rates of 1620, 2700, or 5400 Mbps, lane counts of 1/2/4, and voltage/pre-emphasis combinations before programming hardware.

The clock provider uses the same consumer reference path in prepare/unprepare, derives the current rate from PLL registers, validates requested HDMI clock rates, and triggers PLL common configuration from `.set_rate` when needed.

## Dependencies

The driver depends on PHY core HDMI/DP configure options, clock provider APIs, runtime PM, bulk clocks, reset bulk APIs, regmap MMIO, syscon GRF, OF match data, rational arithmetic helpers, and polling helpers.

The DT node must provide MMIO, a `rockchip,grf` syscon, clocks including `ref`, and reset controls named `apb`, `init`, `cmn`, and `lane`.

## Integration Points

OF compatibles are `rockchip,rk3576-hdptx-phy` and `rockchip,rk3588-hdptx-phy`. The RK3588 match data supports two PHY base addresses, producing pixel clock names indexed by PHY id.

Consumers use `phy_set_mode()` for DP or HDMI submodes, `phy_configure()` for HDMI or DP parameters, `phy_power_on/off()` for enablement, and the registered clock provider for HDMI pixel-clock rate coordination.

## Risks

The PHY and clock provider share hardware through `atomic_t usage_count`; incorrect consumer balancing can keep clocks/resets active or disable hardware while another path still expects it. HDMI still has workaround paths for a bridge driver that passes TMDS rate via bus width or clock rate, so behavior depends on call order between PHY and CCF users.

The file has many opaque register sequences; small table mistakes can affect only specific link rates or modes. DP voltage programming depends on `hdptx->lanes` and `hdptx->link_rate` being configured before voltage updates. Polling timeouts for PLL, PHY clock, lane lock, AUX readiness, and PHY ready are hard failure points on bad clocks, resets, or GRF state.

## Test/Build Signals

Build signals are `module_platform_driver(rk_hdptx_phy_driver)`, `MODULE_DEVICE_TABLE(of, rk_hdptx_phy_of_match)`, runtime PM ops, clock provider ops, and `MODULE_LICENSE("GPL")`.

Runtime diagnostics include probe errors for missing match data, invalid base address, missing clocks/resets/GRF, regmap or PHY provider failures, clock registration failures, invalid HDMI/DP parameters, PLL/PHY/lane readiness timeouts, and warnings for unexpected HDMI rate changes.
