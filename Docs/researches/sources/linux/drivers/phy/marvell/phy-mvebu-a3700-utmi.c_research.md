# Research: sources/linux/drivers/phy/marvell/phy-mvebu-a3700-utmi.c

## Purpose
- Provides Armada 3700 UTMI USB2 PHY support for the USB3/USB2 OTG PHY and the host-only USB2 PHY.
- Programs PLL divisors for a 25 MHz reference and waits for calibration and PLL lock.

## Important APIs/Data Structures
- `struct mvebu_a3700_utmi_caps` distinguishes the USB3/USB2 OTG instance from the host-only instance through `usb32`.
- `struct mvebu_a3700_utmi` stores the PHY registers, USB miscellaneous syscon regmap, capabilities, and PHY handle.
- `mvebu_a3700_utmi_phy_ops` supplies `.power_on` and `.power_off`.

## Control Flow
- Probe maps the UTMI register resource, obtains the `marvell,usb-misc-reg` syscon, selects caps from match data, creates a PHY, powers it off, and registers a simple provider.
- Power-on configures PLL reference and feedback dividers, sets PHY pull-up and suspend bits through syscon, powers OTG and disables charger detection for the USB3/USB2 instance, then polls PLL calibration, impedance calibration, squelch calibration, and PLL ready.
- Power-off clears pull-up and suspend bits and powers down OTG when applicable.

## Dependencies
- Uses generic PHY, `regmap`, `syscon_regmap_lookup_by_phandle()`, OF match data, platform MMIO, and `readl_poll_timeout()`.
- Supported compatibles are `marvell,a3700-utmi-otg-phy` and `marvell,a3700-utmi-host-phy`.

## Integration Points
- USB controller nodes consume the PHY through the OF provider.
- The driver coordinates between the UTMI register block and shared USB miscellaneous registers.

## Risks
- Power-off reads `USB2_PHY_CTRL(usb32)` from `utmi->regs`, while power-on updates that offset through `usb_misc`; this coupling depends on the register mapping matching expectations.
- Calibration timeouts return errors and prevent USB operation.
- OTG-specific charger and DP/DM pull-down handling only runs for `usb32` instances.

## Test/Build Signals
- Module autoload is driven by the OF table.
- Runtime validation includes no "Failed to end USB2..." or "Failed to lock USB2 PLL" messages and successful USB2 enumeration.
