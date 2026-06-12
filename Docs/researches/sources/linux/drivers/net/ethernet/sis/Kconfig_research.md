# Research: sources/linux/drivers/net/ethernet/sis/Kconfig

## Purpose
This Kconfig file exposes Silicon Integrated Systems Ethernet driver options. It gates the vendor submenu and provides options for SiS 900/7016 Fast Ethernet and SiS190/SiS191 Ethernet drivers.

## Important APIs/Data Structures
The symbols are `NET_VENDOR_SIS`, `SIS900`, and `SIS190`. The vendor gate is a PCI-dependent bool defaulting to yes. `SIS900` and `SIS190` are tristate options that depend on `PCI && HAS_IOPORT` and select `CRC32` and `MII`.

## Control Flow
When `NET_VENDOR_SIS` is enabled, users can enable either or both device drivers. Both options support module builds, with module names `sis900` and `sis190` per help text.

## Dependencies
Both concrete drivers require PCI I/O port support, CRC32, and MII helpers. The file does not include source-specific conditionals beyond those symbols.

## Integration Points
The symbols feed the SiS Makefile to compile `sis900.o` and `sis190.o`. They integrate the drivers into the kernel Ethernet vendor menu.

## Risks
The Kconfig only covers build selection; source files for `sis900` and `sis190` are outside this work item, so any deeper API risk is not assessed here. The `HAS_IOPORT` dependency is important because these legacy drivers use port I/O.

## Test/Build Signals
Build signals include correct menu gating under PCI, unavailable driver options without `HAS_IOPORT`, and successful module or built-in compilation for each selected symbol.
