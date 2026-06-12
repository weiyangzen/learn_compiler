# Research: sources/linux/drivers/phy/qualcomm/phy-ath79-usb.c

## Purpose
This file implements a simple Atheros AR71XX/9XXX USB PHY driver. It controls reset lines for the PHY and an optional inverted suspend override signal, exposing power-on and power-off through the generic PHY framework.

## Important APIs/Data Structures
- `struct ath79_usb_phy` stores the required `phy` reset and optional `usb-suspend-override` reset.
- `ath79_usb_phy_ops` implements `.power_on` and `.power_off`.
- `devm_reset_control_get()` and optional reset helpers acquire the hardware controls.

## Control Flow
Probe allocates state, gets reset controls, creates a generic PHY, assigns driver data, and registers a simple OF provider. Power-on asserts the inverted no-suspend override if present, then deasserts the PHY reset. If deasserting PHY reset fails, it unwinds the override. Power-off asserts PHY reset, then deasserts the override to allow suspend behavior; if override deassert fails, it deasserts PHY reset again.

## Dependencies
The driver depends on generic PHY, reset controller APIs, platform driver probing, and OF matching for `qca,ar7100-usb-phy`.

## Integration Points
USB host controller drivers consume the PHY through a simple generic PHY phandle. Kconfig selects both reset controller and generic PHY support for this driver.

## Risks
The suspend override reset has inverted semantics, so naming and assert/deassert ordering are easy to misuse. Power-off error handling can leave the PHY reset deasserted if restoring from override failure succeeds.

## Test/Build Signals
Runtime signals are successful reset acquisition, provider registration, and expected reset line transitions during `phy_power_on()` and `phy_power_off()`. Build selection is through `CONFIG_PHY_ATH79_USB`.
