# Research: sources/linux/drivers/net/ethernet/atheros/atl1c/Makefile

## Purpose

This Makefile defines how the Linux kernel builds the `atl1c` driver object. It is intentionally small: when `CONFIG_ATL1C` is enabled, the build system emits `atl1c.o` from three implementation units: `atl1c_main.o`, `atl1c_hw.o`, and `atl1c_ethtool.o`.

The file is the build-level manifest for the `atl1c` subset. It establishes that the driver is monolithic from the kernel module perspective even though the source is split into lifecycle/data-path code, hardware helper code, and ethtool support.

## Important APIs/Data Structures

There are no C APIs or data structures in this file. The important build variables are:

- `obj-$(CONFIG_ATL1C) += atl1c.o`: includes the driver in the kernel build when the config symbol is selected.
- `atl1c-objs := atl1c_main.o atl1c_hw.o atl1c_ethtool.o`: lists the compilation units linked into `atl1c.o`.

The object list is an API of sorts for the kernel build system: symbols exported across the listed C files must resolve inside this aggregate object or through the kernel.

## Control Flow

The Makefile has no runtime control flow. Build control flow is conditional on `CONFIG_ATL1C`; if the config symbol is unset, no `atl1c.o` target is added. If it is set, Kbuild compiles the three object files and links them into one driver object.

This build flow mirrors runtime responsibilities: `atl1c_main.c` owns PCI/netdev registration, NAPI, rings, interrupts, and data path; `atl1c_hw.c` owns register-level MAC/PHY/EEPROM helpers; `atl1c_ethtool.c` owns user-facing ethtool callbacks.

## Dependencies

The file depends on Linux Kbuild conventions for `obj-*` and `<module>-objs`. It also depends on the `CONFIG_ATL1C` Kconfig symbol being defined elsewhere in the kernel tree.

The listed objects depend on headers in the same directory, especially `atl1c.h` and `atl1c_hw.h`, plus Linux networking, PCI, DMA, MII, ethtool, and workqueue APIs. Those source-level dependencies are not declared here but are implied by the object list.

## Integration Points

The Makefile integrates the driver with kernel configuration and module/built-in construction. It is the point where the split source files become a single loadable or built-in driver unit named `atl1c`.

The `atl1c-objs` line also defines symbol-resolution expectations. For example, `atl1c_main.o` calls hardware helpers from `atl1c_hw.o` and installs ethtool ops from `atl1c_ethtool.o`; all of those symbols must be available during the aggregate link.

## Risks

The risk surface is build completeness. Removing a required object would produce unresolved symbols or a driver missing runtime capabilities. Adding an object from outside the intended driver could alter behavior unexpectedly. Reordering normally does not matter for Kbuild object aggregation, but stale object lists can hide source files that are present but never compiled.

Because the driver is gated only by `CONFIG_ATL1C`, any additional feature-level dependencies must be represented in the source via `#ifdef` or in Kconfig. This file does not express optional subfeatures.

## Test/Build Signals

The primary signal is a successful kernel build with `CONFIG_ATL1C=y` or `CONFIG_ATL1C=m`. Link-time failures would identify missing symbols between `atl1c_main.o`, `atl1c_hw.o`, and `atl1c_ethtool.o`.

Runtime smoke signals after a successful build include the module or built-in driver registering under the `atl1c` PCI driver name, probing supported Atheros/Attansic PCI IDs, and exposing ethtool operations that come from the linked ethtool object.
