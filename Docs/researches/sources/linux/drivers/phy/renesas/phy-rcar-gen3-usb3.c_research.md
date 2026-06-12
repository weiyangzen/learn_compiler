# Research: sources/linux/drivers/phy/renesas/phy-rcar-gen3-usb3.c

## Purpose

This driver exposes the Renesas R-Car Gen3 USB 3.0 PHY through the generic PHY framework. It configures the PHY reference clock source, optional spread-spectrum clocking, reset sequencing, and VBUS detection.

## Important APIs/Data Structures

`struct rcar_gen3_usb3` stores the MMIO base, generic PHY, SSC range, and booleans indicating whether `usb3s_clk` and `usb_extal` are present. The only PHY operation is `rcar_gen3_phy_usb3_init()`, registered through `rcar_gen3_phy_usb3_ops`.

Clock selection helpers include `write_clkset1_for_usb_extal()`, `rcar_gen3_phy_usb3_enable_ssc()`, and `rcar_gen3_phy_usb3_select_usb_extal()`. They write 16-bit hardware registers such as `USB30_CLKSET0`, `USB30_CLKSET1`, `USB30_SSC_SET`, `USB30_PHY_ENABLE`, and `USB30_VBUS_EN`.

## Control Flow

Probe requires a device-tree node, maps one MMIO resource, probes `usb3s_clk` and `usb_extal` clocks by briefly preparing them and checking rates, fails if neither clock is usable, enables runtime PM, creates one PHY, reads optional `renesas,ssc-range`, stores driver data, and registers a simple OF PHY provider.

During PHY init, if there is no `usb3s_clk` but `usb_extal` is available, the driver switches the PHY to USB_EXTAL, optionally enables SSC for the configured range, asserts and releases PHY reset with a short delay, and finally enables VBUS detection unconditionally.

## Dependencies

The driver depends on generic PHY, platform device, OF, runtime PM, clock framework, MMIO access, and sleep delays. It supports only the `renesas,rcar-gen3-usb3-phy` compatible string.

## Integration Points

USB3 controller nodes consume this PHY via a simple OF PHY phandle. Device tree must provide the MMIO resource and at least one valid reference clock name: `usb3s_clk` or `usb_extal`. Optional `renesas,ssc-range` tunes spread-spectrum range and accepts only the explicitly handled values.

## Risks

Unsupported SSC values are only logged in the helper and do not fail probe or init, so an invalid property can silently leave SSC disabled after a runtime error message. Clock presence is inferred from nonzero rate after temporary prepare/enable, which assumes clock providers are already stable. The USB_EXTAL path writes a fixed PLL multiplier and reset sequence; using the driver with mismatched hardware would program invalid timing.

## Test/Build Signals

Compile signals are the availability of PHY, clock, OF, PM, and platform APIs. Runtime validation should show probe success when at least one clock is valid, failure with `This driver needs usb3s_clk and/or usb_extal` when neither is available, and successful PHY init enabling VBUS detection. Hardware tests should cover both native `usb3s_clk` and USB_EXTAL fallback, with SSC ranges 4980, 4492, and 4003 where boards use spread spectrum.
