# Research: sources/linux/drivers/phy/sophgo/phy-cv1800-usb2.c

## Purpose
This file implements the Sophgo CV1800/SG2000 USB2 PHY provider. It sets fixed USB PHY clock rates and exposes a mode-setting PHY operation that programs ID override and VBUS power bits in a parent syscon register.

## Important APIs/Data Structures
`struct cv1800_usb_phy` stores the generic PHY, syscon regmap, spinlock, three clocks, and an OTG support flag. `cv1800_usb_phy_ops` exposes `.set_mode`. Important register fields include `PHY_VBUS_POWER`, `PHY_ID_OVERWRITE_EN`, and `PHY_ID_OVERWRITE_MODE`.

## Control Flow
Probe requires a parent device, gets the parent's syscon regmap, enables `app`, `lpm`, and `stb` clocks with devm helpers, creates the PHY, sets clock rates to 125 MHz, 12 MHz, and roughly 333 kHz, and registers a simple provider. `set_mode` handles device, host, and OTG mode by updating the ID override bits and VBUS power state.

## Dependencies
The driver depends on clk, regmap/syscon, platform device, OF, generic PHY, and bitfield helpers. It expects the PHY device to be a child of a syscon-backed parent.

## Integration Points
The OF compatible is `sophgo,cv1800b-usb2-phy`. Consumers call `phy_set_mode()` from USB role/controller code. The parent syscon register at `REG_USB_PHY_CTRL` is the hardware integration point.

## Risks
`support_otg` is initialized false and never set from match data or DT, so `PHY_MODE_USB_OTG` currently returns success without changing hardware. The struct is allocated with `devm_kmalloc`, so future fields need explicit initialization. `spinlock_t lock` is initialized but not used in register updates.

## Test/Build Signals
Build is controlled by `CONFIG_PHY_SOPHGO_CV1800_USB2`. Runtime signals include successful clock acquisition/rate setting and visible syscon updates when host/device modes are selected by the USB controller.
