# Research: sources/linux/drivers/net/wireless/admtek/Makefile

## Purpose
This Makefile builds the ADMtek ADM8211 wireless driver object when its Kconfig symbol is enabled.

## Important APIs/Data Structures
- `obj-$(CONFIG_ADM8211) += adm8211.o` is the sole build rule.

## Control Flow
Kbuild expands the `obj-*` line according to `CONFIG_ADM8211`, compiling `adm8211.c` into either built-in code or a module object as configured.

## Dependencies
It depends on `CONFIG_ADM8211` from `admtek/Kconfig` and the presence of `adm8211.c`/related headers.

## Integration Points
- Reached from `drivers/net/wireless/Makefile` when `CONFIG_WLAN_VENDOR_ADMTEK` includes the `admtek/` directory.
- Builds the PCI/mac80211 driver implemented in `adm8211.c`.

## Risks
- If the object name diverges from source names, the driver will not build.
- Additional source files would need to be added here explicitly.

## Test/Build Signals
- With `CONFIG_ADM8211=m`, kbuild should produce `adm8211.ko`.
- With `CONFIG_ADM8211=y`, the object should be linked into the kernel image through the wireless subtree.
