# Research: sources/linux/drivers/net/wireless/mediatek/mt76/mt7915/Kconfig

## Purpose
This Kconfig file exposes build-time configuration for the MT7915 family driver and the related MT798x SoC WMAC variant. It defines when the PCIe driver and SoC support can be selected and which common subsystems are pulled in.

## Important APIs/data structures
- `config MT7915E` is a tristate option for MediaTek MT7915E PCIe support.
- `config MT798X_WMAC` is a boolean option for built-in MT7981/MT7986 WMAC support layered on MT7915E.
- `MT7915E` selects `MT76_CONNAC_LIB`, `WANT_DEV_COREDUMP`, and `RELAY`, and depends on `MAC80211` and `PCI`.
- `MT798X_WMAC` depends on `MT7915E` and `ARCH_MEDIATEK || COMPILE_TEST`, and selects `REGMAP`.

## Control flow
Kconfig evaluation first gates MT7915E on mac80211 and PCI. If enabled, it makes the mt76 connac library, relay support, and devcoredump desire available. MT798x WMAC can only be enabled when MT7915E is enabled and the architecture is MediaTek or compile-test mode is active.

## Dependencies
The file depends on the kernel Kconfig system and names shared symbols from mac80211, PCI, relay, devcoredump, regmap, architecture, and mt76 connac support. Its selections correspond to objects and code paths used by `Makefile`, `debugfs.c`, `coredump.c`, and `soc.c`.

## Integration points
`CONFIG_MT7915E` controls whether `mt7915e.o` is built. `CONFIG_MT798X_WMAC` adds SoC support objects in the Makefile. `WANT_DEV_COREDUMP` makes coredump support discoverable, while the actual `coredump.o` object is controlled by `CONFIG_DEV_COREDUMP`.

## Risks
Incorrect dependencies could allow builds without required bus, mac80211, relay, or regmap support. Selecting `WANT_DEV_COREDUMP` does not guarantee `CONFIG_DEV_COREDUMP`; source code must keep fallback stubs correct. MT798x depends on MT7915E despite being SoC WMAC, so disabling PCI-level support disables SoC support too.

## Test/build signals
Useful build signals are `CONFIG_MT7915E=m/y` producing the mt7915e object, `CONFIG_MT798X_WMAC=y` adding SoC code, and compile-test coverage for non-MediaTek architectures. Runtime signals are module availability for PCIe devices and built-in SoC WMAC support only under the configured options.
