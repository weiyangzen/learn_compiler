# Research: sources/linux/drivers/pinctrl/mediatek/Makefile

## Purpose
This Makefile maps MediaTek, Airoha, and Ralink pinctrl Kconfig symbols to the object files that implement the selected shared cores and SoC-specific drivers.

## Important APIs/Data Structures
- Core object mappings: `mtk-eint.o`, `pinctrl-mtk-common.o`, `pinctrl-mtk-common-v2.o`, `pinctrl-mtmips.o`, `pinctrl-moore.o`, and `pinctrl-paris.o`.
- SoC driver mappings: one `obj-$(CONFIG_...) += pinctrl-*.o` entry per supported platform, including `pinctrl-airoha.o`, `pinctrl-mt2701.o`, `pinctrl-mt2712.o`, and `pinctrl-mt6397.o`.

## Control Flow
Kbuild evaluates each `obj-$(CONFIG_SYMBOL)` expression and includes the object when the corresponding Kconfig symbol is `y` or `m`. Core objects appear before SoC drivers so selected shared implementations are built alongside the platform descriptors that use them.

## Dependencies
This file depends entirely on symbols defined in the local Kconfig file and surrounding kernel configuration. It also depends on the source files matching each object name.

## Integration Points
The Kconfig file decides which symbols are enabled; this Makefile turns those decisions into compilation units. Shared core object entries are integration points for many SoC drivers, while SoC-specific entries expose new platform support to the kernel build.

## Risks
A missing object mapping makes an enabled driver silently absent from the build. A mapping without a matching Kconfig symbol or source file breaks Kbuild. The `PINCTRL_MT8189` line uses spacing unlike the surrounding entries, which is harmless to make but worth preserving intentionally if the file is mechanically aligned later.

## Test/Build Signals
Build signals are straightforward: enabling each Kconfig option should compile the corresponding object, and enabling shared options should include only the intended core implementation. `make drivers/pinctrl/mediatek/` under representative configs would catch missing source/object mismatches.
