# Research: sources/linux/drivers/net/wireless/realtek/Makefile

## Purpose
This Makefile routes enabled Realtek wireless Kconfig symbols to the matching driver-family subdirectories.

## Important APIs/Data Structures
- `obj-$(CONFIG_RTL8180)` and `obj-$(CONFIG_RTL8187)` both add `rtl818x/`.
- `obj-$(CONFIG_RTLWIFI)`, `obj-$(CONFIG_RTL8XXXU)`, `obj-$(CONFIG_RTW88)`, and `obj-$(CONFIG_RTW89)` add their respective subdirectories.

## Control Flow
Kbuild evaluates each `obj-$()` assignment and descends into each enabled subdirectory. Enabling either `RTL8180` or `RTL8187` is enough to include `rtl818x/` in the build.

## Dependencies
The file depends on Kconfig-generated `CONFIG_*` symbols and on the listed subdirectories having their own Makefiles.

## Integration Points
- Child Kconfig files define the symbols consumed here.
- `rtl818x/Makefile` further splits PCI and USB rtl818x objects.

## Risks
- Multiple symbols can add the same directory; this is intentional for `rtl818x` but must remain compatible with Kbuild behavior.
- A mismatch between Kconfig names and Makefile symbols will silently omit driver objects.

## Test/Build Signals
- `make M=drivers/net/wireless/realtek` or a full kernel build with Realtek configs enabled should descend into selected subdirectories.
- `CONFIG_RTL8180=m` should eventually build `rtl818x_pci.o` through the nested Makefiles.
