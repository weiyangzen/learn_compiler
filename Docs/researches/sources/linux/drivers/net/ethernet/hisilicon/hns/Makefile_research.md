# Research: sources/linux/drivers/net/ethernet/hisilicon/hns/Makefile

## Purpose
Defines Kbuild object composition for the Hisilicon Network Subsystem (HNS) framework, DSAF acceleration engine, and HNS Ethernet driver.

## Important APIs/Data Structures
Build variables include `obj-$(CONFIG_HNS) += hnae.o`, `obj-$(CONFIG_HNS_DSAF) += hns_dsaf.o`, `hns_dsaf-objs = ...`, `obj-$(CONFIG_HNS_ENET) += hns_enet_drv.o`, and `hns_enet_drv-objs = hns_enet.o hns_ethtool.o`.

## Control Flow
No runtime flow. Kbuild links framework, DSAF, and ENET objects according to selected Kconfig symbols.

## Dependencies
Depends on `CONFIG_HNS`, `CONFIG_HNS_DSAF`, and `CONFIG_HNS_ENET` from the parent Kconfig and on all listed source objects in the `hns/` directory.

## Integration Points
The parent Hisilicon Makefile descends into this folder when `CONFIG_HNS` is enabled. This file then composes the framework, acceleration engine, and Ethernet frontend modules.

## Risks
Object list drift can break links or omit required engine/frontend code. Because DSAF and ENET are multi-object modules, ordering and symbol availability are controlled here.

## Test/Build Signals
Build signals include `hnae.o`, `hns_dsaf.o`, and `hns_enet_drv.o` being produced when their Kconfig options are enabled.
