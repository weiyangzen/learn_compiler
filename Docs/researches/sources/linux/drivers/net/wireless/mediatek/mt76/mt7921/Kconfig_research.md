# Research: sources/linux/drivers/net/wireless/mediatek/mt76/mt7921/Kconfig

## Purpose
This Kconfig file defines build-time configuration symbols for MT7921-family common code and PCIe, SDIO, and USB bus drivers.

## Important APIs/data structures
`MT7921_COMMON` is a hidden tristate selected by bus-specific options and selects `MT792x_LIB` plus `WANT_DEV_COREDUMP`. `MT7921E`, `MT7921S`, and `MT7921U` are user-visible tristate options for PCIe, SDIO, and USB support. They select common or bus support libraries and declare dependencies on `MAC80211` plus `PCI`, `MMC`, or `USB`.

## Control flow
There is no runtime control flow. The configuration flow is selection-based: enabling any bus-specific MT7921 option pulls in `MT7921_COMMON`, which in turn pulls shared MT792x support and coredump infrastructure.

## Dependencies
The file depends on kernel wireless stack symbols (`MAC80211`), bus subsystems (`PCI`, `MMC`, `USB`), and mt76 support symbols (`MT792x_LIB`, `MT76_SDIO`, `MT792x_USB`). It is consumed by Kbuild to decide which objects in the directory are compiled.

## Integration points
The symbols map directly to `Makefile` object groups: `mt7921-common.o`, `mt7921e.o`, `mt7921s.o`, and `mt7921u.o`. They also gate optional testmode object inclusion through the broader `CONFIG_NL80211_TESTMODE` path in the Makefile.

## Risks
Incorrect dependencies can expose invalid build combinations, such as SDIO without MMC or PCIe without PCI. Because `MT7921_COMMON` is hidden, all feature selection must be maintained from bus-specific symbols. Missing `select` statements can cause unresolved references to shared mt792x helpers.

## Test/build signals
Useful build signals are `M`, `Y`, and disabled combinations for `MT7921E`, `MT7921S`, and `MT7921U`, including allmodconfig-style builds. Link success confirms symbol selection matches the Makefile object split.
