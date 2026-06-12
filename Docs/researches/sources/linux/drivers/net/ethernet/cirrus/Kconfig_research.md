# Research: sources/linux/drivers/net/ethernet/cirrus/Kconfig

## Purpose
This Kconfig file defines configuration options for Cirrus Ethernet drivers. It gates the vendor menu and exposes options for CS89x0 ISA/platform drivers, EP93xx Ethernet, and Macintosh CS89x0 cards.

## Important APIs/Data Structures
- `NET_VENDOR_CIRRUS` controls whether Cirrus driver options are shown.
- `CS89x0` is a hidden tristate selected by concrete CS89x0 variants.
- `CS89x0_ISA` enables ISA CS89x0 support and selects `NETDEV_LEGACY_INIT`.
- `CS89x0_PLATFORM` enables platform-driver CS89x0 support.
- `EP93XX_ETH` enables EP93xx SoC Ethernet and selects `MII`.
- `MAC89x0` enables Macintosh CS89x0 Nubus/LC-PDS support.

## Control Flow
Kconfig first presents the vendor gate if platform dependencies match. Inside `if NET_VENDOR_CIRRUS`, users can select specific drivers whose dependencies match the target architecture and bus support. Selected symbols then drive object inclusion in the Cirrus Makefile.

## Dependencies
The vendor gate depends on `ISA || EISA || ARM || MAC || COMPILE_TEST`. Individual options depend on bus or architecture symbols such as `HAS_IOPORT_MAP`, `ISA`, `ARM`, `ARCH_EP93XX`, `MAC`, and `COMPILE_TEST`.

## Integration Points
This file integrates Cirrus Ethernet drivers into the kernel configuration system. Its symbols are consumed by `sources/linux/drivers/net/ethernet/cirrus/Makefile`.

## Risks
Dependency mistakes can expose drivers on unsupported architectures or hide valid configurations. `CS89x0_ISA` explicitly excludes `PPC32` and requires `CS89x0_PLATFORM=n`; changing those constraints could create duplicate or broken builds.

## Test/Build Signals
Configuration tests should verify menu visibility for ISA, ARM, MAC, and COMPILE_TEST builds. Build signals include correct object selection for `CONFIG_CS89x0`, `CONFIG_EP93XX_ETH`, and `CONFIG_MAC89x0`.
