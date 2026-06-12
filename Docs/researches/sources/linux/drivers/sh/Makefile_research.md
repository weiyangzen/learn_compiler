# Research: sources/linux/drivers/sh/Makefile

## Purpose
Controls which SuperH-specific driver subdirectories and support objects are built.

## Important APIs/Data Structures
Build rules include `intc/` for `CONFIG_SH_INTC`, legacy `clk/` for `CONFIG_HAVE_CLK` when `CONFIG_COMMON_CLK` is not `y`, `maple/` for `CONFIG_MAPLE`, and always-built `pm_runtime.o`.

## Control Flow
There is no runtime control flow. Kbuild evaluates the conditional object assignments and descends into enabled subdirectories or compiles `pm_runtime.o`.

## Dependencies
Depends on Kbuild variables `CONFIG_SH_INTC`, `CONFIG_COMMON_CLK`, `CONFIG_HAVE_CLK`, and `CONFIG_MAPLE`.

## Integration Points
Connects the top-level drivers build to the SH interrupt controller, legacy SH clock framework, Dreamcast Maple bus, and default SH runtime PM domain support.

## Risks
The legacy clock directory is intentionally skipped when common clock is enabled; changing that condition could build conflicting clock frameworks. `pm_runtime.o` is unconditional, so it must remain safe on configurations that include this Makefile.

## Test/Build Signals
Build-matrix signals include `CONFIG_SH_INTC=y`, `CONFIG_HAVE_CLK=y` with and without `CONFIG_COMMON_CLK=y`, `CONFIG_MAPLE=y/m`, and a baseline build verifying `pm_runtime.o` compiles.
