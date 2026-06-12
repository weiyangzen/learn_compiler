# Research: sources/linux/drivers/soc/ixp4xx/Kconfig

## Purpose
This Kconfig fragment defines IXP4xx SoC support for the hardware Queue Manager and Network Processor Engines.

## Important APIs and Data Structures
The symbols are `CONFIG_IXP4XX_QMGR` and `CONFIG_IXP4XX_NPE`, both tristate. The menu is visible under `ARCH_IXP4XX || COMPILE_TEST`. `IXP4XX_NPE` selects `FW_LOADER` and `MFD_SYSCON`.

## Control Flow
Kconfig exposes the two support options under the IXP4xx menu and passes selected symbols to the Makefile.

## Dependencies
Both drivers are intended for IXP4xx or compile-test builds. NPE additionally depends on firmware loading and syscon access through selected symbols.

## Integration Points
Ethernet and HSS drivers are described as automatic selectors of these support drivers. The Makefile uses the symbols to build `ixp4xx-qmgr.o` and `ixp4xx-npe.o`.

## Risks
The help text notes these are support drivers usually selected by consumers; manual misconfiguration can omit required infrastructure for dependent Ethernet/HSS drivers.

## Test and Build Signals
Configuration tests should verify menu gating and NPE symbol selects. Build tests should compile both drivers with `COMPILE_TEST`.
