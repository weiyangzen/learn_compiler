# Research: sources/linux/drivers/net/ethernet/amd/xgbe/Makefile

## Purpose
This Makefile defines the kbuild composition for the AMD XGBE Ethernet driver. It builds `amd-xgbe.o` when `CONFIG_AMD_XGBE` is enabled and conditionally adds PCI, DCB, and debugfs support objects based on their Kconfig symbols.

## Important APIs/Data Structures
The file does not define C APIs or data structures. Its important build variables are `obj-$(CONFIG_AMD_XGBE) += amd-xgbe.o`, `amd-xgbe-objs`, `amd-xgbe-$(CONFIG_PCI)`, `amd-xgbe-$(CONFIG_AMD_XGBE_DCB)`, and `amd-xgbe-$(CONFIG_DEBUG_FS)`.

## Control Flow
Build flow is declarative. The base driver object is composed from main, driver, device, descriptor, ethtool, MDIO, timestamping, PTP/PPS, I2C, PHY, platform, and selftest objects. Optional objects are linked only when matching kernel configuration options are enabled.

## Dependencies
The Makefile depends on kbuild composite-object behavior. The conditional entries indicate compile-time dependencies on PCI support for `xgbe-pci.o`, DCB support for `xgbe-dcb.o`, and debugfs support for `xgbe-debugfs.o`.

## Integration Points
This file is the build integration point for the XGBE source set. It determines which feature-specific implementation files are present in the final `amd-xgbe` object and therefore which symbols must be available to the rest of the driver.

## Risks
Feature objects must remain aligned with Kconfig guards in the C code. If an optional source is referenced without the corresponding object being linked, builds can fail. If a feature object is linked while its dependencies are disabled, compile or link errors can also result.

## Test/Build Signals
Useful signals are kernel builds with `CONFIG_AMD_XGBE` enabled, plus matrix builds toggling `CONFIG_PCI`, `CONFIG_AMD_XGBE_DCB`, and `CONFIG_DEBUG_FS`. There is no runtime behavior in this Makefile itself.
