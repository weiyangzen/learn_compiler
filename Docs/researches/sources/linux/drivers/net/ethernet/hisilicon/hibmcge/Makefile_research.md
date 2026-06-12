# Research: sources/linux/drivers/net/ethernet/hisilicon/hibmcge/Makefile

## Purpose
Defines the HIBMCGE driver module composition for the Hisilicon BMC Gigabit Ethernet driver.

## Important APIs/Data Structures
Uses `ccflags-y += -I$(src)`, `obj-$(CONFIG_HIBMCGE) += hibmcge.o`, and `hibmcge-objs` to aggregate `hbg_main.o`, `hbg_hw.o`, `hbg_mdio.o`, `hbg_irq.o`, `hbg_txrx.o`, `hbg_ethtool.o`, `hbg_debugfs.o`, `hbg_err.o`, and `hbg_diagnose.o`.

## Control Flow
Kbuild links the listed objects into a single `hibmcge` module or built-in object when `CONFIG_HIBMCGE` is enabled.

## Dependencies
Depends on the parent Kconfig selection, the local headers being visible through `-I$(src)`, and each listed C file compiling against the kernel networking, PCI, PHY, page-pool, debugfs, and ethtool APIs.

## Integration Points
This file ties the HIBMCGE implementation slices into one driver binary and is the build boundary for adding or removing driver components.

## Risks
Forgetting to list a new implementation file causes unresolved symbols or missing features. Removing a file without updating `hibmcge-objs` breaks the module build.

## Test/Build Signals
The key signal is successful compilation/link of `hibmcge.o` under `CONFIG_HIBMCGE=m` or `y`.
