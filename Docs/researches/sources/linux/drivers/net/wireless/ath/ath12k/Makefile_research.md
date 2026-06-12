# Research: sources/linux/drivers/net/wireless/ath/ath12k/Makefile

## Purpose
The ath12k `Makefile` defines the object composition for the ath12k module and optional feature objects. It maps Kconfig symbols to compiled source files.

## Important APIs/Data Structures
- `obj-$(CONFIG_ATH12K) += ath12k.o` builds the main composite module.
- `ath12k-y` lists required core objects: core, HAL, WMI, MAC, regulatory, HTC, QMI, DP, CE, peer, dbring, MHI, PCI, monitor, firmware, and P2P support.
- Conditional object lines add `ahb.o`, debugfs files, `acpi.o`, `trace.o`, `wow.o`, `coredump.o`, `testmode.o`, and `thermal.o`.
- `obj-$(CONFIG_ATH12K) += wifi7/` includes the ath12k Wi-Fi 7 subdirectory whenever the base driver is enabled.
- `CFLAGS_trace.o := -I$(src)` makes local `trace.h` discoverable for the tracing framework.

## Control Flow
The file has build-system control flow only. Kbuild expands `ath12k-y` and `ath12k-$(CONFIG_...)` into the final object list based on configuration. Optional runtime features only exist if their objects are linked.

## Dependencies
The Makefile depends on symbols defined in `Kconfig` and broader kernel symbols such as `CONFIG_ACPI`, `CONFIG_PM`, `CONFIG_NL80211_TESTMODE`, and `CONFIG_THERMAL`. It assumes the listed C files and the `wifi7/` subdirectory exist.

## Integration Points
- `Kconfig` controls which conditional entries are active.
- `acpi.c`, `ahb.c`, and WoW support are compiled only when their corresponding symbols are enabled.
- Trace support requires both the object and the include flag to let generated trace code find local definitions.

## Risks
- Missing a conditional object can produce unresolved symbols only under specific configs.
- Adding a source file to the wrong bucket can make optional code mandatory or leave required code absent.
- Because `pci.o` is in the base object list while `ahb.o` is optional, bus support assumptions are encoded directly in the build layout.

## Test/Build Signals
- Useful signals are successful `allmodconfig`/targeted ath12k builds across combinations of `CONFIG_ATH12K_AHB`, `CONFIG_ACPI`, `CONFIG_PM`, debugfs, tracing, coredump, thermal, and testmode.
- Link failures under a config usually point to a missing conditional object or a symbol compiled out by an unexpected Kconfig gate.
