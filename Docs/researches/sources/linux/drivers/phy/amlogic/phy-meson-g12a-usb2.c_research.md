# Research: sources/linux/drivers/phy/amlogic/phy-meson-g12a-usb2.c

## Purpose
This driver initializes the Meson G12A/A1 USB2 PHY. It programs the MPLL, calibration, analog tuning, disconnect thresholds, and reset/clock lifecycle for an 8-bit UTMI USB2 PHY.

## Important APIs/Data Structures
`enum meson_soc_id` distinguishes G12A from A1. `struct phy_meson_g12a_usb2_priv` holds device, regmap, `xtal` clock, reset, and SoC id. The PHY ops only implement `.init` and `.exit`; mode is explicitly left to the UTMI bus. Registers `PHY_CTRL_R0..R23` describe PLL, calibration, BGR, OTG, and analog settings.

## Control Flow
Probe maps MMIO, reads match data for SoC id, creates a regmap, gets the `xtal` clock and `phy` reset, deasserts reset, creates the PHY, sets bus width to 8, and registers `of_phy_simple_xlate`. Init enables the clock, resets the PHY, waits, disables ACA, programs a 480 MHz MPLL from 24 MHz, applies SoC-specific PLL and analog/calibration tuning, then writes disconnect threshold and PMA update fields. Exit resets the PHY and disables the clock when reset succeeds.

## Dependencies
The driver uses generic PHY, regmap MMIO, clocks, reset controls, OF match data, and bitfield helpers. It expects a clock named `xtal` and reset named `phy`.

## Integration Points
Compatible strings are `amlogic,g12a-usb2-phy` and `amlogic,a1-usb2-phy`. USB controller drivers consume it through the PHY provider and get an 8-bit UTMI bus width.

## Risks
The PLL and analog values are fixed and SoC-specific; wrong match data can misprogram the PHY. Exit disables the clock only when reset succeeds, so a reset failure leaves the clock prepared. The driver has no `.power_on` or `.set_mode`, so consumers must rely on init/exit semantics and UTMI mode handling.

## Test/Build Signals
Build coverage comes from Amlogic PHY configuration. Runtime signals include clean init/exit, stable USB2 enumeration, correct G12A versus A1 tuning, and no reset or clock errors.
