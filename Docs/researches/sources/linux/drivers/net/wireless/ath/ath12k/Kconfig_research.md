# Research: sources/linux/drivers/net/wireless/ath/ath12k/Kconfig

## Purpose
`Kconfig` exposes build-time configuration for the ath12k Wi-Fi 7 driver. It defines the base ath12k module and optional AHB, debug, debugfs, tracing, and coredump features.

## Important APIs/Data Structures
- `config ATH12K` is the main tristate for Qualcomm Technologies Wi-Fi 7 support and selects QMI, MHI, QRTR, QRTR_MHI, and optional PCI power-control sequencing.
- `config ATH12K_AHB` enables AHB bus support, depends on ath12k and remoteproc, and selects Qualcomm MDT loader and SCM support.
- `config ATH12K_DEBUG`, `ATH12K_DEBUGFS`, `ATH12K_TRACING`, and `ATH12K_COREDUMP` gate diagnostics and dump collection.

## Control Flow
Kconfig has no runtime control flow. Its dependency and select graph controls which source files are built and which code paths exist. Enabling `ATH12K` builds the main module; enabling `ATH12K_AHB` adds platform/AHB support; diagnostics options add debugfs, trace, and coredump objects via the Makefile.

## Dependencies
The base driver depends on `MAC80211`, `HAS_DMA`, and `PCI`. AHB additionally depends on `REMOTEPROC`. Debugfs depends on `MAC80211_DEBUGFS`; tracing depends on `EVENT_TRACING`; coredump selects `WANT_DEV_COREDUMP`.

## Integration Points
- `Makefile` consumes these symbols to include `ahb.o`, debugfs objects, `trace.o`, and `coredump.o`.
- The base symbol also causes the `wifi7/` subdirectory to build.
- Platform code in `ahb.c` is only available when `ATH12K_AHB` is enabled.

## Risks
- The base `ATH12K` dependency on `PCI` means non-PCI-only builds must still satisfy PCI to build ath12k, even if AHB is desired.
- `select` statements can silently pull in subsystem helpers; dependency mismatches show up as link or probe failures rather than local compile errors.
- Optional diagnostics have performance/storage tradeoffs and may alter what symbols are available to other objects.

## Test/Build Signals
- Build matrix signals include `ATH12K=m/y`, `ATH12K_AHB=y`, debugfs/tracing/coredump toggles, and `CONFIG_ACPI`, `CONFIG_PM`, `CONFIG_THERMAL`, and testmode combinations handled in the Makefile.
- Configuration errors usually surface as unmet Kconfig dependencies, missing selected subsystem symbols, or missing object links.
