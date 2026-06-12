# Research: sources/linux/drivers/phy/phy-pistachio-usb.c

## Purpose
This file implements the IMG Pistachio USB2.0 PHY provider. It selects the reference clock strap, maps the actual clock rate to an FSEL code, enables the PHY clock, and waits for PHY/UTMI clock-valid status.

## Important APIs/Data Structures
`struct pistachio_usb_phy` stores the device, CR_TOP regmap, PHY clock, and reference-clock selector. `fsel_rate_map[]` maps supported clock rates to register encodings. PHY ops are power_on and power_off.

## Control Flow
Probe resolves the `img,cr-top` syscon phandle, gets clock `usb_phy`, reads required property `img,refclk`, creates a generic PHY, and registers a simple provider. Power-on enables the clock, writes the strap reference selector, checks that XO crystal mode uses 12 MHz, finds the FSEL index for the actual clock rate, writes FSEL, then polls for `USB_PHY_STATUS_RX_PHY_CLK` and `USB_PHY_STATUS_RX_UTMI_CLK` while also detecting `VBUS_FAULT`. Failures disable the clock. Power-off disables the clock.

## Dependencies
The driver depends on clk APIs, regmap/syscon, OF properties, jiffies/time helpers, delays, and generic PHY.

## Integration Points
Device tree compatible `img,pistachio-usb-phy` exposes a single PHY to USB controller consumers. `dt-bindings/phy/phy-pistachio-usb.h` supplies reference selector values such as `REFCLK_XO_CRYSTAL`.

## Risks
Unsupported clock rates and missing `img,refclk` fail power-on/probe. The status poll uses a 200 ms timeout and can delay probe or runtime paths. VBUS fault immediately aborts with `-EIO`.

## Test/Build Signals
Build signal is availability of Pistachio PHY DT bindings and generic PHY. Runtime signal is provider registration, accepted clock/refclk combinations, no VBUS fault, and both PHY/UTMI clock status bits becoming set.
