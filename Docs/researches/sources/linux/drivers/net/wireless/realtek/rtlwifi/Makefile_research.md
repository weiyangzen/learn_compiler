# Research: sources/linux/drivers/net/wireless/realtek/rtlwifi/Makefile

## Purpose
This `Makefile` maps `rtlwifi` Kconfig symbols to kernel objects and chip subdirectories. It builds the shared `rtlwifi.o` core, optional PCI/USB transport modules, per-chip modules, common chip directories, and the Bluetooth coexistence object.

## Important APIs/Data Structures
The key build targets are `obj-$(CONFIG_RTLWIFI) += rtlwifi.o`, with `rtlwifi-objs` composed from `base.o`, `cam.o`, `core.o`, `debug.o`, `efuse.o`, `ps.o`, `rc.o`, `regd.o`, and `stats.o`. Transport modules are `rtl_pci.o` from `pci.o` and `rtl_usb.o` from `usb.o`.

Subdirectory entries route chip symbols to folders such as `rtl8192c/`, `rtl8192ce/`, `rtl8192cu/`, `rtl8192se/`, `rtl8192d/`, `rtl8192de/`, `rtl8192du/`, `rtl8723ae/`, `rtl8723be/`, `rtl8188ee/`, `rtl8723com/`, `rtl8821ae/`, and `rtl8192ee/`. `CONFIG_RTLBTCOEXIST` routes into `btcoexist/`.

## Control Flow
The kernel build system evaluates `obj-$()` lines based on selected Kconfig symbols. When `CONFIG_RTLWIFI` is enabled, the shared core object is linked from the listed object files. Device-specific symbols then cause their subdirectories to be built, and bus symbols add PCI or USB transport modules as separate objects.

## Dependencies
This file depends on symbols declared in the sibling `Kconfig` and on the kernel Kbuild object-composition conventions. It assumes the referenced source files and subdirectories provide their own Makefiles or object rules where needed.

## Integration Points
The Makefile is the build bridge between `Kconfig` and the source tree. `base.c` is part of `rtlwifi.o`, so exported functions from the base layer are available to per-chip and bus modules. The `btcoexist/` entry connects the common coexistence implementation to chips that select `RTLBTCOEXIST`.

## Risks
An omitted object in `rtlwifi-objs` can remove exported shared functionality from all rtlwifi chips. A mismatched Kconfig symbol or directory name silently prevents expected code from compiling. The empty `rtl8192c_common-objs +=` stanza is inert but could confuse future edits if treated as a real object definition.

## Test/Build Signals
Build signals are Kbuild success for `CONFIG_RTLWIFI`, `CONFIG_RTLWIFI_PCI`, `CONFIG_RTLWIFI_USB`, and representative chip symbols. Link failures usually indicate missing object inclusion or broken symbol selection. Module listing should show the common, transport, and chip modules expected from the selected Kconfig set.
