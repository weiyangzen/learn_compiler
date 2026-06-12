# Research: sources/linux/drivers/clk/davinci/Makefile

## Purpose
This Makefile selects which DaVinci clock driver objects are compiled for the Linux common clock build, and it gates the whole directory on `CONFIG_COMMON_CLK`.

## Important APIs/Data Structures
- `obj-y += pll.o` and `obj-y += psc.o` make the generic DaVinci PLL and PSC implementations unconditional once `COMMON_CLK` is enabled.
- `obj-$(CONFIG_ARCH_DAVINCI_DA8XX)` and `obj-$(CONFIG_ARCH_DAVINCI_DA850)` conditionally add DA8xx/DA850-specific CFGCHIP, PLL, and PSC description files.

## Control Flow
- Kbuild evaluates `ifeq ($(CONFIG_COMMON_CLK), y)` first.
- If true, generic providers are always built, and SoC-specific description files are added only for matching architecture symbols.
- If false, none of the DaVinci clock objects in this directory are compiled.

## Dependencies
- Depends on the kernel Kbuild system and architecture Kconfig symbols.
- Ties the generic sources (`pll.c`, `psc.c`) to the description headers and tables in the DA850-specific files.

## Integration Points
- Controls whether platform drivers and `postcore_initcall()` logic in the DaVinci sources ever reach the link stage.
- Encodes the split between reusable controller logic and board/SoC-specific clock topology files.

## Risks
- Misconfigured Kconfig symbols can silently omit required clocks while still compiling the rest of the kernel.
- The generic objects are always built when `COMMON_CLK=y`, so they must tolerate absent matching devices at runtime.

## Test/Build Signals
- Build signals are straightforward: object presence in `vmlinux` or modules depends directly on the listed config symbols.
- Regression surface is mostly Kconfig/Kbuild integration rather than runtime logic.
