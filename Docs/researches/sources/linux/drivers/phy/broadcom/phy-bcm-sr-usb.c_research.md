# Research: sources/linux/drivers/phy/broadcom/phy-bcm-sr-usb.c

## Purpose
This driver initializes Broadcom Stingray USB PHYs, supporting either a combo high-speed/superspeed pair or a standalone high-speed PHY.

## Important APIs/Data Structures
`enum bcm_usb_phy_version` distinguishes combo and HS-only variants. `struct bcm_usb_phy_cfg` stores type, version, register base, PHY handle, and per-variant register offsets. Offset tables describe combo SS, combo HS, and HS-only register positions. PHY ops implement `.init` and `.reset`.

## Control Flow
Probe maps the register resource, gets the OF match version, creates one or two PHYs depending on version, stores the configuration array as driver data, and registers a custom xlate. For combo PHYs, xlate uses argument 0 to select HS or SS; HS-only returns the single PHY. SS init programs PCTL, clears suspend, starts PLL sequence, releases PLL reset, waits 30 ms, and polls PLL lock. HS init toggles PLL reset and polls lock. Reset toggles `CORERDY` for HS PHYs.

## Dependencies
The driver depends on generic PHY, platform MMIO, OF matching, polling helpers, delays, and direct register access.

## Integration Points
Compatible strings are `brcm,sr-usb-combo-phy` and `brcm,sr-usb-hs-phy`. USB controllers consume the appropriate PHY by phandle argument for combo instances.

## Risks
The xlate path assumes combo phandles include an index and uses `WARN_ON` for out-of-range values. PLL lock failures return errors from init. Register offset tables must match the hardware variant exactly.

## Test/Build Signals
Runtime signals include PHY provider registration, successful PLL lock polling for HS and SS PHYs, correct combo index selection, and USB high-speed/superspeed enumeration.
