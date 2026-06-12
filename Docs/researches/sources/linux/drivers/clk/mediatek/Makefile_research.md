# Research: sources/linux/drivers/clk/mediatek/Makefile

## Purpose
This Makefile is the build map for the MediaTek common clock subsystem subtree. It ties Kconfig symbols to concrete object files, separating shared framework pieces such as `clk-gate.o`, `clk-apmixed.o`, `clk-cpumux.o`, and `clk-fhctl.o` from SoC- and subsystem-specific drivers like `clk-mt2701.o`, `clk-mt2712-mm.o`, or `clk-mt6779-venc.o`.

## Important APIs/Data Structures
There are no C APIs here; the important structure is the set of `obj-$(CONFIG_...) += ...` assignments. Those lines encode which platform driver units are compiled for each `CONFIG_COMMON_CLK_*` symbol and therefore describe the subsystem’s build-time topology.

## Control Flow
Kbuild evaluates each `obj-$(CONFIG_...)` expression during kernel build planning. If a symbol is enabled, the listed objects are compiled and linked into the directory’s built-in archive or module aggregation; if disabled, the corresponding code is excluded entirely.

## Dependencies
The file depends on Kconfig symbols defined elsewhere in the kernel tree and on the presence of every referenced `.c` translation unit. Shared helpers such as `clk-mtk.o`, `clk-pll.o`, `clk-mux.o`, `reset.o`, `clk-gate.o`, and `clk-cpumux.o` are foundational dependencies for many of the SoC drivers listed later.

## Integration Points
This file is where new MediaTek clock drivers become part of the kernel build. The grouping shows that MT2701/MT2712 use split subsystem drivers, MT6765 and MT6779 mix monolithic and leaf drivers, and FHCTL support is optionally layered on top with `CONFIG_COMMON_CLK_MEDIATEK_FHCTL`.

## Risks
Incorrect symbol-to-object mapping can silently drop clock providers from a build or create unresolved references if a helper object is omitted. Because many leaf drivers assume shared helper objects are present, a mistaken edit here can fail late at link time rather than at compile time.

## Test/Build Signals
The clearest signal is successful Kbuild resolution for the selected `CONFIG_COMMON_CLK_*` options. The file also exposes intended coverage: any missing object in a final image when a matching config is enabled points back to this mapping first.
