# Research: sources/linux/drivers/net/ethernet/cavium/Makefile

## Purpose
This Makefile routes Cavium Ethernet builds into the common, Thunder, LiquidIO, and Octeon subdirectories when `CONFIG_NET_VENDOR_CAVIUM` is enabled.

## Important APIs/Data Structures
- `obj-$(CONFIG_NET_VENDOR_CAVIUM) += common/`
- `obj-$(CONFIG_NET_VENDOR_CAVIUM) += thunder/`
- `obj-$(CONFIG_NET_VENDOR_CAVIUM) += liquidio/`
- `obj-$(CONFIG_NET_VENDOR_CAVIUM) += octeon/`

## Control Flow
There is no runtime control flow. The file is a build-time dispatcher for the Cavium Ethernet subtree.

## Dependencies
- The only direct dependency is `CONFIG_NET_VENDOR_CAVIUM`.
- Per-driver dependency handling is delegated to each subdirectory and the symbols defined in `Kconfig`.

## Integration Points
- This file connects the top-level networking build to shared Cavium PTP code, Thunder NIC code, LiquidIO PF/VF code, and Octeon management Ethernet code.
- It relies on subdirectory Makefiles to decide which objects to build under each family.

## Risks
- Because every subdirectory is entered under the vendor symbol, subdirectory Makefiles must remain robust when their specific feature symbols are disabled.
- Build failures in a disabled driver family should not occur if subdirectory object rules are correctly guarded.

## Test/Build Signals
- Enabling `CONFIG_NET_VENDOR_CAVIUM` should cause Kbuild to descend into all four subdirectories.
- Disabling the vendor symbol should exclude this subtree from the build.
