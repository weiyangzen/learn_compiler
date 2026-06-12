# Research: sources/linux/drivers/clk/mstar/Kconfig

## Purpose
- Declares the Kconfig options for the MStar/Sigmastar MSC313 CPU PLL and MPLL clock drivers.

## Important APIs/Data Structures
- `config MSTAR_MSC313_CPUPLL` gates the CPU PLL driver on `ARCH_MSTARV7 || COMPILE_TEST`.
- `config MSTAR_MSC313_MPLL` gates the MPLL driver and selects `REGMAP_MMIO`.

## Control Flow
- Build-time only: enabling the symbols determines whether the corresponding source files are compiled and linked.

## Dependencies
- Tied to Kconfig infrastructure and the `ARCH_MSTARV7`, `COMPILE_TEST`, and `REGMAP_MMIO` symbols.

## Integration Points
- Consumed by the sibling `Makefile` to include `clk-msc313-cpupll.o` and `clk-msc313-mpll.o`.

## Risks
- The help text is concise; platform integrators must infer that MPLL depends on regmap-backed MMIO support.

## Test/Build Signals
- Build signal: both options default on for `ARCH_MSTARV7`, which increases default coverage on native builds.
