# Research: sources/linux/drivers/phy/hisilicon/phy-hi3660-usb3.c

## Purpose
This driver initializes and shuts down the HiSilicon HI3660 USB3 PHY. It coordinates several syscon register blocks to enable clocks, deassert resets, configure reference-clock selection, set VBUS-valid signals, and apply a default PHY parameter.

## Important APIs/Data Structures
`struct hi3660_priv` stores the device and regmaps for peripheral CRG, pctrl, sctrl, and USB3 OTG block. `hi3660_phy_ops` implements `.init` and `.exit`. Register definitions cover clock/reset gates, USB reference isolation, TCXO enable, USB3 PHY muxing, USB2/USB3 powerdown bits, VBUS-valid control, and default PHY parameter programming.

## Control Flow
Probe resolves required syscon phandles, obtains the USB3 OTG regmap from the parent node, creates a Generic PHY, and registers a simple provider. Init enables USB3 reference and ACLK gates, deasserts USB3 OTG and PHY resets, disables reference isolation, enables TCXO, selects the PHY clock path, clears USB2/USB3 powerdown bits, enables ABB gating, writes the default parameter to `USBOTG3_CTRL4`, enables SSP reference, and forces VBUS valid. Exit reverses the sequence by clearing VBUS valid, disabling SSP reference and ABB gating, powering down HSP/SSP, disabling TCXO and clocks, re-enabling isolation, and asserting resets.

## Dependencies
The driver depends on Generic PHY, syscon/regmap, OF platform probing, and bitfield/register helpers. It is selected by `PHY_HI3660_USB` and uses compatible string `hisilicon,hi3660-usb-phy`.

## Integration Points
The USB controller consumes this PHY through `of_phy_simple_xlate`. Device tree must provide the expected HiSilicon syscon phandles and place the PHY beneath the USB3 OTG syscon node so the parent regmap lookup works.

## Risks
All hardware resources are syscon-backed; missing or reordered parent nodes cause probe failure. Init has many register writes where a mid-sequence error can leave partially enabled clocks or deasserted resets. The default PHY parameter is hard-coded, so board-specific signal tuning is not represented here.

## Test/Build Signals
Build coverage comes from `CONFIG_PHY_HI3660_USB`. Runtime signals are successful syscon lookup, PHY provider registration, no init error logs, and successful USB3 enumeration after PHY init. Exit should leave clocks and resets in a low-power state without regmap errors.
