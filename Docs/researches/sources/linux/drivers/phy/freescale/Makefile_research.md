# Research: sources/linux/drivers/phy/freescale/Makefile

## Purpose

This Makefile maps Freescale/NXP PHY Kconfig symbols to their implementation object files.

## Important APIs and Data Structures

The relevant rules for this work item are:

- `obj-$(CONFIG_PHY_MIXEL_MIPI_DPHY) += phy-fsl-imx8-mipi-dphy.o`
- `obj-$(CONFIG_PHY_FSL_IMX8M_PCIE) += phy-fsl-imx8m-pcie.o`

The file also builds i.MX8MQ USB, Mixel LVDS, i.MX8QM HSIO, Layerscape Lynx 28G, and Samsung HDMI PHY objects when their symbols are enabled.

## Control Flow

kbuild expands each `obj-$()` line based on the corresponding `CONFIG_` value. Built-in selections produce built-in objects; module selections produce modules; unset symbols skip their object files.

## Dependencies

The Makefile relies on the symbols defined in `drivers/phy/freescale/Kconfig` and on source files with matching basenames in the same directory.

## Integration Points

This file is the build integration layer for Freescale PHY drivers. For the Mixel MIPI DPHY and i.MX8M PCIe PHY, it connects their Kconfig options to the platform drivers that expose generic PHY providers.

## Risks

Object names must stay synchronized with source filenames. Adding or renaming a driver without updating this file will cause either missing driver coverage or a kbuild failure.

## Test and Build Signals

With `CONFIG_PHY_MIXEL_MIPI_DPHY=m`, kbuild should produce `phy-fsl-imx8-mipi-dphy.ko`. With `CONFIG_PHY_FSL_IMX8M_PCIE=m`, kbuild should produce `phy-fsl-imx8m-pcie.ko`. Built-in configurations should include the same objects in the Freescale PHY directory build.
