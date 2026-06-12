# Research: sources/linux/drivers/clk/zynqmp/Makefile

## Purpose
Kbuild manifest that links the ZynqMP clock controller pieces into the kernel when `CONFIG_ARCH_ZYNQMP` is enabled.

## Important APIs/Data Structures
- object selection rules: CONFIG_ARCH_ZYNQMP->pll.o clk-gate-zynqmp.o divider.o clk-mux-zynqmp.o clkc.o

## Control Flow
This file has build-graph rather than runtime flow. Kbuild evaluates each `obj-$(CONFIG_...)` assignment, selects the matching objects, and folds them into the final driver archive.

## Dependencies
- build dependencies are expressed entirely through `CONFIG_*`-gated object lists

## Integration Points
- directly controls whether the referenced objects are linked into the driver subtree

## Risks
- Build-time changes can silently remove hardware support or select incompatible timer backends, so regressions may only appear as missing drivers or link failures under certain defconfigs.

## Test/Build Signals
- Primary build signal is whether the expected objects are compiled and linked when their `CONFIG_*` selectors are enabled.
- Regressions usually show up as undefined references, missing probe code, or a driver never appearing in the built image.
