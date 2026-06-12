# Research: sources/linux/drivers/net/wireless/ath/wil6210/Makefile

## Purpose
`Makefile` defines how the wil6210 driver object is assembled from its component source files under kernel kbuild.

## Important APIs and Data Structures
- `obj-$(CONFIG_WIL6210) += wil6210.o` builds the composite driver object when the Kconfig symbol is enabled.
- `wil6210-y` lists always-included objects such as `main.o`, `netdev.o`, `cfg80211.o`, `pcie_bus.o`, `wmi.o`, `interrupt.o`, `txrx.o`, `txrx_edma.o`, `debug.o`, `rx_reorder.o`, `fw.o`, `pm.o`, `pmc.o`, `wil_platform.o`, `ethtool.o`, `wil_crash_dump.o`, and `p2p.o`.
- `wil6210-$(CONFIG_WIL6210_DEBUGFS)` conditionally includes `debugfs.o`.
- `wil6210-$(CONFIG_WIL6210_TRACING)` conditionally includes `trace.o`.
- `CFLAGS_trace.o := -I$(src)` makes local trace headers visible to the tracing framework.

## Control Flow
- Kbuild combines the listed objects into `wil6210.o`.
- Conditional object variables are expanded according to Kconfig selections.
- The trace object gets an explicit include path so generated or local trace headers can be found.

## Dependencies
- Depends directly on Kconfig symbols defined in the same directory's `Kconfig`.
- Object names imply dependencies on wil6210 source files and their internal headers.
- `cfg80211.o`, `debug.o`, and other objects are part of the same composite module and can share non-static symbols.

## Integration Points
- The main `WIL6210` Kconfig option controls whether this Makefile contributes a module/built-in object.
- `cfg80211.c` and `debug.c` from this work item are always compiled when wil6210 is enabled.
- Optional debugfs and tracing code is integrated through object inclusion, not runtime probing.

## Risks
- Adding source files without updating `wil6210-y` leaves code unbuilt.
- Removing or renaming objects here breaks the composite module link.
- Trace include path changes can break tracepoint compilation even when non-tracing builds pass.

## Test and Build Signals
- Build with `CONFIG_WIL6210=m` and built-in to validate composite object generation.
- Build with `CONFIG_WIL6210_DEBUGFS` and `CONFIG_WIL6210_TRACING` toggled to validate conditional object lists.
- Link failures indicate missing exported/non-static symbols between component objects.
