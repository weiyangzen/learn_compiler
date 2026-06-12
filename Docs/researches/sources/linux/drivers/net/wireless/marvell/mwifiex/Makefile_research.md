# Research: sources/linux/drivers/net/wireless/marvell/mwifiex/Makefile

## Purpose

This Makefile defines how the mwifiex core and transport modules are built. It lists the object files that make up the core driver, conditionally adds debugfs support, builds SDIO/PCIe/USB transport modules, and enables endian checking.

## Important APIs/Data Structures

- `mwifiex-y` aggregates core objects including main/init, firmware command/event logic, TX/RX, WMM, 11n/11ac/11h, scan/join, station/UAP paths, cfg80211, ethtool, and TDLS.
- `mwifiex-$(CONFIG_DEBUG_FS) += debugfs.o` conditionally adds debugfs diagnostics.
- `obj-$(CONFIG_MWIFIEX) += mwifiex.o` builds the core module or built-in object.
- `mwifiex_sdio-y`, `mwifiex_pcie-y`, and `mwifiex_usb-y` define transport-specific module contents.
- `ccflags-y += -D__CHECK_ENDIAN` enables endian annotation checking for this directory.

## Control Flow

- Kbuild evaluates `CONFIG_MWIFIEX` to decide whether to link the `mwifiex.o` composite object.
- Core object ordering is declared by repeated `mwifiex-y += ...` lines; all listed features are compiled into the core when the core is enabled.
- Transport config symbols independently add `mwifiex_sdio.o`, `mwifiex_pcie.o`, and/or `mwifiex_usb.o`.
- PCIe transport includes both `pcie.o` and `pcie_quirks.o`.

## Dependencies

- Kconfig symbols from the adjacent `Kconfig` file.
- Kbuild composite-object semantics for `*-y` variables.
- Source files named in the object lists must compile against shared mwifiex headers.
- Endian-check annotations in firmware-facing structs are expected to be meaningful under `__CHECK_ENDIAN`.

## Integration Points

- The core object list pulls in the files researched in this group: `11n.o`, `11ac.o`, `11n_aggr.o`, `11n_rxreorder.o`, and `11h.o`.
- Transport modules depend on the core driver symbols and are selected separately by bus-specific Kconfig options.
- Debugfs support integrates only when the kernel-wide debugfs config is enabled.

## Risks

- Adding a source file without updating `mwifiex-y` leaves code unbuilt.
- Transport modules can be built without debugfs diagnostics if `CONFIG_DEBUG_FS` is disabled, changing observability.
- Since 11n, 11ac, and 11h are unconditional core objects, compile errors in those feature files break all mwifiex builds even for devices not using a feature.
- Endian-check define can expose sparse warnings if firmware fields are manipulated without conversions.

## Test/Build Signals

- Build signal: `make M=drivers/net/wireless/marvell/mwifiex` with relevant configs should produce the core and selected transport modules.
- Link signal: all symbols referenced across core files must resolve within the composite `mwifiex.o`.
- Config matrix signal: test core-only, SDIO, PCIe, USB, and debugfs-enabled builds to cover conditional object rules.
