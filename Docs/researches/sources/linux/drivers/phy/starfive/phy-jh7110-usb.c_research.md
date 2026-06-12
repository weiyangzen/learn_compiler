# Research: sources/linux/drivers/phy/starfive/phy-jh7110-usb.c

## Purpose
This file implements the StarFive JH7110 USB2 PHY provider used with the Cadence USB controller. It sets the 125 MHz clock, enables an application clock, configures RX clock mode, handles low-speed keepalive by USB role, and connects the USB2 split syscon bit.

## Important APIs/Data Structures
`struct jh7110_usb2_phy` stores the PHY, MMIO base, SYS syscon regmap, `125m` and `app_125m` clocks, and current PHY mode. `jh7110_usb2_phy_ops` exposes `.init`, `.exit`, and `.set_mode`.

## Control Flow
Probe acquires clocks, maps MMIO, creates the PHY, registers a provider, then resolves the `starfive,jh7110-sys-syscon` regmap by compatible. Init sets the USB 125 MHz clock rate, enables the app clock, and sets RX normal power. `set_mode` accepts USB host/device/OTG, toggles LS keepalive for non-device modes, and sets the syscon split bit. Exit disables the app clock.

## Dependencies
The driver uses clk, syscon/regmap, platform MMIO, generic PHY, USB OF definitions, and OF compatible lookup.

## Integration Points
The compatible is `starfive,jh7110-usb-phy`. USB role/controller code calls `.set_mode`. The SYS syscon bit `USB_PDRSTN_SPLIT` connects the USB2 PHY path.

## Risks
The provider is registered before syscon lookup completes, though probe returns an error if lookup fails. Clock-rate setting can fail in init, and consumers must handle PHY init failure. Mode defaults to zero, so first requested mode may compare equal if enum zero matches a valid mode on future changes.

## Test/Build Signals
Build is controlled by `CONFIG_PHY_STARFIVE_JH7110_USB`. Runtime signals include successful 125 MHz rate setting, app clock enable/disable balance, syscon split update, and correct keepalive behavior in host versus device mode.
