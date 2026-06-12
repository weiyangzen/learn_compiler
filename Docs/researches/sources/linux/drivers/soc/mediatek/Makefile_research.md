# Research: sources/linux/drivers/soc/mediatek/Makefile

## Purpose
This Makefile maps MediaTek SoC Kconfig symbols to driver objects. It is the compilation bridge between the menu entries in `Kconfig` and the C implementation files in this directory.

## Important APIs/Data Structures
The key data is the set of `obj-$(CONFIG_...)` assignments. `CONFIG_MTK_MMSYS` includes both `mtk-mmsys.o` and `mtk-mutex.o`, while the other listed symbols each add one object.

## Control Flow
Kbuild evaluates each `obj-$(CONFIG_...)` variable. A value of `y` links the object built-in, `m` builds a module when supported, and unset excludes it. The file has no procedural control flow.

## Dependencies
The Makefile depends on Kconfig symbols being correctly defined. Source-level dependencies are indirect: enabled objects must compile against the Linux headers and any selected subsystems declared in Kconfig.

## Integration Points
This file integrates all MediaTek SoC drivers into the kernel build. The MMSYS entry is important because the mutex driver is built under the same `CONFIG_MTK_MMSYS` switch rather than a separate config.

## Risks
An object entry without matching dependencies can expose missing-header or missing-symbol failures. The shared MMSYS switch means users cannot build `mtk-mmsys.o` without also compiling `mtk-mutex.o`.

## Test/Build Signals
A useful signal is `make drivers/soc/mediatek/` under configurations enabling each symbol. For `CONFIG_MTK_MMSYS=m`, both `mtk-mmsys.o` and `mtk-mutex.o` should be built as part of the same module/build selection.
