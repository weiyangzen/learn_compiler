# Research: sources/linux/drivers/phy/spacemit/phy-k1-usb2.c

## Purpose
This file implements the SpacemiT K1 USB2 PHY driver. It programs PLL divider and line-state behavior, manages the PHY clock, handles reset sequencing, toggles PLL power, and exposes a disconnect callback for host disconnect clearing.

## Important APIs/Data Structures
`struct spacemit_usb2phy` stores the generic PHY, prepared clock, and a regmap over the MMIO register window. `phy_regmap_config` configures 32-bit regmap access. `spacemit_usb2phy_ops` provides `.init`, `.exit`, and `.disconnect`.

## Control Flow
Probe gets a prepared clock, maps the MMIO resource, wraps it in a regmap, creates the PHY, and registers a simple provider. Init enables the clock, waits briefly, writes the 24 MHz PLL divider configuration, polls `PHY_PLL_RDY`, releases internal PHY resets, enables clock gates, configures HSTXP and host disconnect behavior. Exit disables the clock. Disconnect writes the high-speed host disconnect clear bit.

## Dependencies
The driver depends on clk, platform MMIO, regmap MMIO, generic PHY, USB OF definitions, and `regmap_read_poll_timeout`.

## Integration Points
The OF compatible is `spacemit,k1-usb2-phy`. USB controller drivers consume the simple PHY provider and can trigger the `.disconnect` operation through the generic PHY API.

## Risks
The init error path calls `clk_disable()` immediately after a failed `clk_enable()`, which may be harmless but deserves scrutiny for clock prepare/enable balance. PLL lock timeout disables the clock and returns an error, leaving later controller init dependent on retry behavior. The driver assumes a 24 MHz reference through hard-coded divider values.

## Test/Build Signals
Build is controlled by `CONFIG_PHY_SPACEMIT_K1_USB2`. Runtime signals include PLL-ready polling success, correct USB2 enumeration, and disconnect recovery through `PHY_K1_HS_HOST_DISC_CLR`.
