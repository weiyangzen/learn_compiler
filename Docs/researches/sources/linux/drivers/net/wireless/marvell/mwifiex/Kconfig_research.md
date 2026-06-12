# Research: sources/linux/drivers/net/wireless/marvell/mwifiex/Kconfig

## Purpose

This Kconfig file defines configuration options for the Marvell/NXP mwifiex wireless driver and its SDIO, PCIe, and USB transport modules.

## Important APIs/Data Structures

- `config MWIFIEX` is the core tristate option for Marvell 802.11n/ac chipsets and depends on `CFG80211`.
- `config MWIFIEX_SDIO` enables the SDIO transport for listed SD87xx/SD89xx chipsets and depends on `MWIFIEX && MMC`.
- `config MWIFIEX_PCIE` enables the PCIe transport for listed 8766/8897/8997 devices and depends on `MWIFIEX && PCI`.
- `config MWIFIEX_USB` enables the USB transport for listed USB8766/8797/8997 devices and depends on `MWIFIEX && USB`.
- Transport options select firmware loading, and SDIO/PCIe select device coredump support.

## Control Flow

- Kernel configuration first enables or modules `MWIFIEX`, then optionally enables one or more bus transports.
- Selected transport symbols control which transport objects are linked by the Makefile.
- When built as modules, the core module is named `mwifiex`, with transports named `mwifiex_sdio`, `mwifiex_pcie`, and `mwifiex_usb`.

## Dependencies

- `CFG80211` is mandatory for the core wireless stack integration.
- `MMC`, `PCI`, or `USB` are required for the respective transport.
- `FW_LOADER` is selected by each transport because firmware files are needed at runtime.
- `WANT_DEV_COREDUMP` is selected for SDIO and PCIe diagnostics.

## Integration Points

- This file is sourced by the kernel wireless driver Kconfig hierarchy to expose mwifiex options.
- The Makefile consumes the symbols through `obj-$(CONFIG_MWIFIEX*)` rules.
- Firmware packaging and module autoloading depend on which transport configs are enabled.

## Risks

- Enabling the core without a transport builds common code but provides no bus binding.
- Missing firmware loading support would prevent devices from starting, so each transport selects `FW_LOADER`.
- Help text chip lists must stay aligned with actual ID tables in transport files, or users may misconfigure kernels.
- Device coredump support differs by transport; USB lacks `WANT_DEV_COREDUMP` selection in this file.

## Test/Build Signals

- Build signal: enabling `CONFIG_MWIFIEX=m/y` builds the core; enabling transport symbols builds corresponding modules or built-ins.
- Configuration signal: dependency resolution should hide transport options when their bus subsystem is disabled.
- Runtime signal: successful firmware load and transport probe verify that Kconfig selections produced usable modules.
