# Research: sources/linux/drivers/phy/hisilicon/phy-hi6220-usb.c

## Purpose
This driver controls the HiSilicon HI6220 USB PHY through syscon registers. It toggles USB OTG and PicoPHY resets, powers the PHY, selects OTG PHY routing, forces VBUS-valid behavior, and programs an eye-pattern parameter.

## Important APIs/Data Structures
`struct hi6220_priv` stores the device pointer and peripheral control regmap. `hi6220_phy_ops` provides `.init` and `.exit`, mapped to `hi6220_phy_start()` and `hi6220_phy_exit()`. Helper functions `hi6220_phy_init()` and `hi6220_phy_setup()` write control/reset registers such as `SC_PERIPH_CTRL4`, `CTRL4_PICO_SIDDQ`, reset set/clear registers, and `SC_PERIPH_CTRL8`.

## Control Flow
Probe looks up `hisilicon,peripheral-syscon`, allocates the private state, creates a Generic PHY, attaches driver data, and registers a simple provider. Init calls `hi6220_phy_setup(true)`: it selects OTG PHY, clears SIDDQ, sets VBUS-valid external select/value, disables OTG, asserts and deasserts reset bits with delays, writes the eye-pattern parameter, and releases the PHY. Exit calls `hi6220_phy_setup(false)`, which powers down PicoPHY and asserts reset bits.

## Dependencies
The driver depends on Generic PHY, MFD syscon/regmap, platform device probing, and delay helpers. It is selected by `PHY_HI6220_USB` and uses compatible string `hisilicon,hi6220-usb-phy`.

## Integration Points
HI6220 USB controller nodes consume the PHY through the Generic PHY provider. Device tree must provide the peripheral syscon phandle so the driver can access shared SoC control registers.

## Risks
The reset and power sequence is hard-coded with fixed delays and does not poll hardware-ready bits. A regmap error midway through setup returns an error but may leave reset or SIDDQ in a partially changed state. Eye-pattern tuning is fixed by `EYE_PATTERN_PARA`; no device tree override exists in this file.

## Test/Build Signals
Build coverage comes from `CONFIG_PHY_HI6220_USB`. Runtime signals are successful syscon lookup and absence of regmap errors during `phy_init()` and `phy_exit()`. USB OTG enumeration and suspend/resume behavior validate the reset and VBUS-valid programming.
