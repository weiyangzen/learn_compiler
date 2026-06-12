# Research: sources/linux/drivers/net/wireless/mediatek/mt76/mt7615/Kconfig

## Purpose
This Kconfig file defines build-time options for the mt7615/mt7663 driver family. It separates common code from PCIe, MT7622 WMAC, USB, and SDIO variants and expresses the kernel subsystem dependencies needed for each transport.

## Important APIs/Data Structures
`MT7615_COMMON` is a hidden tristate selected by concrete variants. It selects `WANT_DEV_COREDUMP` and `MT76_CONNAC_LIB`, indicating shared coredump and Connac MCU/helper dependencies.

`MT7615E` enables MediaTek MT7615E/MT7663E PCIe support and depends on `MAC80211` and `PCI`. `MT7622_WMAC` enables the built-in MT7622 SoC WMAC support, depends on `MT7615E` plus `ARCH_MEDIATEK || COMPILE_TEST`, selects `REGMAP`, and defaults to yes when available. `MT7663_USB_SDIO_COMMON` is hidden common code for USB/SDIO transports. `MT7663U` selects `MT76_USB` and depends on `USB`; `MT7663S` selects `MT76_SDIO` and depends on `MMC`.

## Control Flow
Kconfig selection determines which objects in the Makefile are built. Enabling a concrete transport selects the relevant common symbol, which pulls in common mt7615 sources and transport helpers. The MT7622 option is subordinate to the PCIe driver option even though it builds SoC-specific code.

## Dependencies
The configuration depends on mac80211, PCI, USB, MMC, MediaTek architecture or compile-test infrastructure, REGMAP, and shared mt76 symbols. The `select` statements assume those lower-level symbols are safe to force when the transport option is enabled.

## Integration Points
The Makefile uses these symbols to produce `mt7615-common.o`, `mt7615e.o`, `mt7663-usb-sdio-common.o`, `mt7663u.o`, and `mt7663s.o`. The help text documents supported device classes and module-building expectations for kernel configuration users.

## Risks
Because `MT7622_WMAC` depends on `MT7615E`, disabling the PCIe option also hides SoC WMAC support. `default y` for MT7622 under the dependency set can unexpectedly include SoC code in MediaTek builds. Hidden common symbols must continue to be selected by every concrete transport that needs shared code.

## Test/Build Signals
Build-matrix signals include `MT7615E=m/y`, `MT7622_WMAC=y`, `MT7663U=m/y`, and `MT7663S=m/y` configurations. Expected results are correct object inclusion, module aliases from transport files, no missing symbols from common code, and successful compile-test coverage for MT7622 when `ARCH_MEDIATEK` is unavailable.
