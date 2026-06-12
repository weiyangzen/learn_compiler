# Research: sources/linux/drivers/phy/hisilicon/phy-hi3670-usb3.c

## Purpose
This driver initializes the HiSilicon HI3670/Kirin970 USB3 PHY and its USB2 companion signals. It configures reference-clock source, TCA routing, USB31 PHY CR bus access, VBUS-valid overrides, SSC, and board-tunable eye/vboost parameters.

## Important APIs/Data Structures
`struct hi3670_priv` stores syscon regmaps for peripheral CRG, pctrl, sctrl, and USB31 misc registers plus tuning values. `hi3670_phy_ops` implements `.init` and `.exit`. The PHY CR helpers (`hi3670_phy_cr_read()`, `hi3670_phy_cr_write()`, and supporting clock/ack/address functions) implement a small serial control protocol through `USB_MISC_CFG54/58`. Tuning uses `hisilicon,eye-diagram-param` and `hisilicon,tx-vboost-lvl`.

## Control Flow
Probe resolves syscon phandles, uses the parent node as the USB31 misc regmap, reads optional tuning properties or defaults, creates the Generic PHY, and registers a provider. Init asserts controller/PHY reset bits, configures the PHY clock depending on `SCTRL_SCDEEPSLEEPED` clock-selection state, exits USB2 IDDQ and USB3 test powerdown, deasserts PHY resets, marks analog/PCS/PMA power stable, configures TCA for USB31 host-device routing, enables SSC, deasserts controller resets, forces USB3 and USB2 VBUS-valid signals, then writes eye and vboost parameters. Exit asserts PHY reset and disables either TCXO or the USB2 PHY reference clock depending on selected clock source.

## Dependencies
The driver depends on Generic PHY, syscon/regmap, OF properties, bitfield helpers, and polling/delay APIs. It is selected by `PHY_HI3670_USB` and uses compatible string `hisilicon,hi3670-usb-phy`.

## Integration Points
The USB controller consumes the PHY through a simple OF PHY provider. Device tree must provide `hisilicon,pericrg-syscon`, `hisilicon,pctrl-syscon`, and `hisilicon,sctrl-syscon`, with the PHY under the USB3 OTG BC syscon parent. Optional tuning properties allow board-level electrical adjustment.

## Risks
The CR-bus read/write path has short retry loops and may return `-ETIMEDOUT` if PHY handshake timing changes. Init has many dependent regmap writes; errors after reset deassertion can leave hardware partially active. `hi3670_is_abbclk_selected()` treats missing or unreadable `sctrl` as false and logs errors, making clock-path decisions dependent on syscon availability. TCA is hard-coded for USB31 routing and does not expose Type-C orientation control.

## Test/Build Signals
Build coverage is via `CONFIG_PHY_HI3670_USB`. Runtime signals include successful syscon lookup, no "failed to config phy clock" or "failed to init phy" messages, successful CR read/write of TX vboost, and USB3 link operation with both ABB and pad clock-source configurations where applicable.
