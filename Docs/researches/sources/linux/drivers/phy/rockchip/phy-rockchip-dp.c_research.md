# Research: sources/linux/drivers/phy/rockchip/phy-rockchip-dp.c

## Purpose

This driver exposes the RK3288 DisplayPort PHY as a generic PHY. It selects the internal eDP reference clock path, controls PHY SIDDQ power state through GRF bits, and manages the required 24 MHz PHY clock.

## Important APIs/Data Structures

`struct rockchip_dp_phy` holds the device pointer, parent GRF regmap, and `phy_24m` clock. `rockchip_dp_phy_ops` implements `.power_on` and `.power_off`, both delegated to `rockchip_set_phy_state()`.

The driver writes `GRF_SOC_CON12` using high-word write-mask bits for `GRF_EDP_REF_CLK_SEL_INTER` and `GRF_EDP_PHY_SIDDQ`.

## Control Flow

Probe validates the device node and parent node, allocates state, gets the `24m` clock, sets it to 24 MHz, maps the parent's syscon regmap, selects the internal eDP reference clock in GRF, creates one PHY, assigns driver data, and registers a simple OF PHY provider.

Power-on writes SIDDQ on-state to the GRF and enables `phy_24m`. Power-off disables the clock first, then writes SIDDQ off-state to the GRF.

## Dependencies

The driver depends on generic PHY, platform device, OF, clock framework, syscon/regmap, and a parent node that represents the GRF syscon. Kconfig limits it to `ARCH_ROCKCHIP && OF` and selects `GENERIC_PHY`.

## Integration Points

The display pipeline consumes the PHY via the `rockchip,rk3288-dp-phy` compatible. The node must be under a GRF syscon parent and provide a `24m` clock. The PHY provider uses `of_phy_simple_xlate()`.

## Risks

The driver assumes the parent OF node is the GRF syscon; a different hierarchy fails probe. The 24 MHz rate is forced during probe, so clock providers that cannot set exactly that rate will prevent PHY availability. There is no runtime PM or reset handling, so power sequencing depends entirely on clock and GRF writes.

## Test/Build Signals

Build requires the clock, regmap, syscon, platform, OF, and generic PHY APIs. Runtime signals include successful GRF lookup, successful `clk_set_rate(24 MHz)`, provider registration, and DP link bring-up after power-on. Power testing should confirm SIDDQ bit transitions and clock enable/disable around display use.
