# Research: sources/linux/drivers/phy/hisilicon/Kconfig

## Purpose
This Kconfig file declares build-time options for HiSilicon PHY drivers covering HI6220 USB, HI3660 USB3, HI3670 USB3, HI3670 PCIe, HiSTB COMBPHY, HiSilicon INNO USB2, and HIX5HD2 SATA PHY support.

## Important APIs/Data Structures
The important symbols are `PHY_HI6220_USB`, `PHY_HI3660_USB`, `PHY_HI3670_USB`, `PHY_HI3670_PCIE`, `PHY_HISTB_COMBPHY`, `PHY_HISI_INNO_USB2`, and `PHY_HIX5HD2_SATA`. Most are tristate and select `GENERIC_PHY`; syscon-backed drivers also select `MFD_SYSCON`.

## Control Flow
Kconfig evaluation exposes each option when architecture and compile-test constraints are met. Enabling a symbol causes the matching Makefile object to be built as built-in or module according to the tristate value.

## Dependencies
Most options depend on `ARCH_HISI && ARM64` or `COMPILE_TEST`; HI6220 also depends on `HAS_IOMEM`. INNO USB2 depends on `ARCH_HISI || COMPILE_TEST`. HIX5HD2 SATA is narrower, depending on `ARCH_HIX5HD2`, `OF`, and `HAS_IOMEM`.

## Integration Points
These symbols are consumed by `drivers/phy/hisilicon/Makefile` to include the matching object files. They also feed distribution/kernel configuration choices for platform PHY support.

## Risks
The HIX5HD2 SATA option lacks `COMPILE_TEST`, so it receives less generic build coverage than the others. Differences in dependency strictness may hide missing include or API changes on non-target platforms. Help text is concise and does not list compatible strings or required device tree resources.

## Test/Build Signals
Build verification is a matrix of `y`, `m`, and disabled settings for each symbol under native HiSilicon and `COMPILE_TEST` configurations. Expected outputs are the object mappings listed in the Hisilicon Makefile.
