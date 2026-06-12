# Research: sources/linux/drivers/phy/hisilicon/phy-hix5hd2-sata.c

## Purpose
This driver initializes the HiSilicon HIX5HD2 SATA PHY. It programs reference clock multiplier, reset, spread-spectrum/reference-pad settings, SATA speed mode, amplitude, and pre-emphasis values through a syscon regmap.

## Important APIs/Data Structures
`struct hix5hd2_priv` stores the device and peripheral-control regmap. `enum phy_speed_mode` names GEN1/GEN2/GEN3 modes. `hix5hd2_sata_phy_ops` implements `.init`. Register definitions cover `SATA_PHY0_CTLL`, `SATA_PORT_PHYCTL`, `SATA_PORT_PHYCTL1`, and `SATA_PORT_PHYCTL2`.

## Control Flow
Probe resolves the syscon regmap, creates one Generic PHY, attaches private data, and registers a simple provider. Init programs the MPLL multiplier based on reference clock assumptions, releases PHY reset, enables SSP reference and SSC, selects reference pad usage, configures speed mode fields, and writes amplitude/pre-emphasis values for GEN1/GEN2/GEN3.

## Dependencies
The driver depends on Generic PHY, MFD syscon/regmap, OF platform probing, and bit manipulation helpers. It is selected by `PHY_HIX5HD2_SATA` and supports compatible string `hisilicon,hix5hd2-sata-phy`.

## Integration Points
The SATA controller consumes the PHY through the Generic PHY provider. Device tree supplies the peripheral control syscon used for all register writes.

## Risks
The driver performs initialization only and has no power-off or runtime PM path. It does not poll for PLL lock or PHY readiness after programming. Clock assumptions are encoded in constants for 50 MHz and 100 MHz multipliers, but the selected path is not dynamically derived from a clock object.

## Test/Build Signals
Build coverage is via `CONFIG_PHY_HIX5HD2_SATA`. Runtime signals are successful syscon lookup and SATA link negotiation at expected speeds. Failures are likely to appear as no link, downshift, or unstable SATA link because there are few explicit driver error messages after probe.
