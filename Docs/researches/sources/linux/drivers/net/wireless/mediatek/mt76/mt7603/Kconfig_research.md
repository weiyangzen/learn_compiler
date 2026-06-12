# Research: sources/linux/drivers/net/wireless/mediatek/mt76/mt7603/Kconfig

## Purpose
This Kconfig entry exposes the MT7603E PCIe and MT76x8 SoC WLAN driver option to the kernel configuration system.

## Important APIs/Data Structures
- `config MT7603E` defines the tristate symbol controlling this driver.
- `select MT76_CORE` pulls in the shared mt76 core support.
- `depends on MAC80211` and `depends on PCI` constrain when the option is visible/buildable.

## Control Flow
When the user enables `MT7603E` built-in or as a module, Kbuild evaluates the symbol and lets the `mt7603/Makefile` include `mt7603e.o`. The help text documents that the same option covers PCIe MT7603E and the WLAN core on MT7628/MT7688 SoCs.

## Dependencies
This configuration depends on the mac80211 stack and PCI support, and it selects the shared mt76 core. Platform SoC support is compiled through the same driver object once the symbol is enabled.

## Integration Points
The symbol is referenced by `mt7603/Makefile` and indirectly controls module initialization in `main.c`, including registration of both platform and PCI drivers.

## Risks
The explicit PCI dependency can hide the driver in kernels that want only SoC WMAC support without PCI. Any rename of `MT7603E` must be synchronized with Makefile and module packaging.

## Test/Build Signals
Build signals are that `CONFIG_MT7603E=m` produces `mt7603e.ko` and `CONFIG_MT7603E=y` links the driver built-in. Configuration testing should verify that required mt76 core and mac80211 objects are available.
