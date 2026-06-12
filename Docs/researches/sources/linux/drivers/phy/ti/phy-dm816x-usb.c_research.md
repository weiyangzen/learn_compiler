# Research: sources/linux/drivers/phy/ti/phy-dm816x-usb.c

## Purpose
This file implements the TI DM816x USB PHY driver for Synopsys SR70LX USB2 PHY instances. It provides a generic PHY, also registers a legacy `usb_phy`, and uses syscon registers to set clock source, sleep/power bits, and analog tuning values.

## Important APIs and Data Structures
`struct dm816x_usb_phy` stores the syscon regmap, device, instance index, reference clock, legacy `usb_phy`, and USB control register offsets. The generic `phy_ops` only implement `.init`. Runtime PM callbacks enable/disable the reference clock and update per-instance power bits. USB OTG callbacks `set_host` and `set_peripheral` populate the legacy `usb_otg` structure.

## Control Flow
Probe allocates state, reads the MMIO resource only to derive the PHY control register offset, obtains a `syscon` phandle regmap, sets shared `usb_ctrl` to `0x20`, determines instance 1 when the derived `usbphy_ctrl` offset is `0x2c`, allocates the legacy OTG wrapper, gets and prepares `refclk`, enables runtime PM, creates the generic PHY/provider, and registers the legacy USB PHY. Init warns on non-24 MHz refclk, programs USB_CTRL clock/sleep bits, and writes TX rise, reference, and pre-emphasis tuning bits into USBPHY_CTRL. Runtime resume enables the clock and powers the instance; suspend powers it off and disables the clock.

## Dependencies
The driver depends on generic PHY, legacy USB PHY companion APIs, common clock framework, runtime PM, syscon/regmap, OF platform probing, and the platform memory resource used to identify which PHY instance is being initialized.

## Integration Points
Device-tree consumers acquire the generic PHY through `of_phy_simple_xlate`. Older USB code can find the registered `usb_phy` and attach host/peripheral handles through `usb_otg`. The `syscon` phandle is the main integration point with the SoC control module.

## Risks
Comments state that DM816x rev C may ignore USB_CTRL writes; behavior can vary by silicon revision. The register offsets are derived from resource start bits, so incorrect DT resources can silently target the wrong instance. Runtime suspend writes `val = ~BIT(instance)` with a narrow mask, which relies on regmap masking to ignore unrelated high bits. `usb_add_phy_dev()` return value is not checked.

## Test and Build Signals
Successful build needs the DM816x PHY driver and USB PHY APIs. Probe logs expose missing resources, syscon, or refclk. Runtime signals are successful `clk_prepare`, PHY provider registration, stable generic PHY init, legacy USB PHY registration, and correct power transitions through runtime PM while USB host/device users attach.
