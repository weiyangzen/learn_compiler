# Research: sources/linux/drivers/net/ethernet/pensando/ionic/Makefile

## Purpose
This Makefile defines the object composition of the Pensando/AMD Ionic Ethernet driver.

## Important APIs/Data Structures
`obj-$(CONFIG_IONIC) := ionic.o` declares the final kbuild target. `ionic-y` lists the core objects: `ionic_main.o`, `ionic_bus_pci.o`, `ionic_devlink.o`, `ionic_dev.o`, `ionic_debugfs.o`, `ionic_lif.o`, `ionic_rx_filter.o`, `ionic_ethtool.o`, `ionic_txrx.o`, `ionic_stats.o`, `ionic_fw.o`, and `ionic_aux.o`. `ionic-$(CONFIG_PTP_1588_CLOCK) += ionic_phc.o` conditionally adds PTP hardware-clock support.

## Control Flow
Kbuild compiles the listed objects and links them into a single `ionic.o` composite object. The conditional PTP object is included only when the PTP clock subsystem is enabled.

## Dependencies
The list reflects cross-file dependencies: PCI bus probe, devlink, device command/register logic, debugfs, LIF/netdev logic, RX filters, ethtool, datapath, statistics, firmware flashing, auxiliary bus, and optional PHC support. The top-level `CONFIG_IONIC` gate comes from Kconfig.

## Integration Points
The vendor Makefile descends here. The module name visible to users is `ionic`, matching `IONIC_DRV_NAME` in `ionic.h` and PCI driver registration in `ionic_bus_pci.c`.

## Risks
Omitting any core object causes unresolved symbols or feature loss because the driver is split across many implementation files. Optional `ionic_phc.o` must remain tied to `CONFIG_PTP_1588_CLOCK` because timestamp reporting in ethtool can fall back when PHC support is absent.

## Test/Build Signals
Build signals include successful linkage of `ionic.o` with all cross-object references resolved, and conditional inclusion of `ionic_phc.o` only under `CONFIG_PTP_1588_CLOCK`. A module build should emit a single `ionic.ko`.
