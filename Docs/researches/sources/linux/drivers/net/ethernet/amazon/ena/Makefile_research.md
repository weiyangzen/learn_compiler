# Research: sources/linux/drivers/net/ethernet/amazon/ena/Makefile

## Purpose

This Makefile defines how the Elastic Network Adapter driver is assembled by Kbuild.

## Important APIs/Data Structures

- `obj-$(CONFIG_ENA_ETHERNET) += ena.o` declares the final ENA driver object.
- `ena-y` lists the translation units linked into `ena.o`: `ena_netdev.o`, `ena_com.o`, `ena_eth_com.o`, `ena_ethtool.o`, `ena_xdp.o`, `ena_phc.o`, `ena_devlink.o`, and `ena_debugfs.o`.

## Control Flow

Kbuild includes `ena.o` only when `CONFIG_ENA_ETHERNET` is enabled. The `ena-y` list is unconditional inside that build and forms one composite object from netdev, communication, datapath, ethtool, XDP, PHC, devlink, and debugfs components.

## Dependencies

This file depends on the `CONFIG_ENA_ETHERNET` symbol and on the listed C objects existing in the same directory. The current research scope includes only a subset of those objects.

## Integration Points

The Makefile ties together `ena_com.c`, `ena_eth_com.c`, `ena_debugfs.c`, and `ena_devlink.c` from this work item with other ENA components outside the allowed file list, such as netdev, ethtool, XDP, and PHC code.

## Risks

Because `ena-y` is a single composite driver, missing compile compatibility in any listed object breaks the whole ENA build. Feature-specific files such as debugfs and PHC still appear in the object list, so their internal preprocessor guards and Kconfig dependencies must keep unsupported configurations buildable.

## Test/Build Signals

Build signals are direct: `CONFIG_ENA_ETHERNET=y` should link `ena.o` into the kernel, while `m` should produce an `ena.ko` module with all listed objects included.
