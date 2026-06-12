# Research: sources/linux/drivers/clk/ti/Kconfig

## Purpose
This Kconfig file exposes the standalone TI ADPLL driver option used by DM814x-class systems.

## Important APIs/Data Structures
- Defines `CONFIG_COMMON_CLK_TI_ADPLL` as a `tristate`.
- Depends on `ARCH_OMAP2PLUS || COMPILE_TEST`.
- Defaults to `y` for `SOC_TI81XX`.

## Control Flow
The file only influences configuration:
1. If the symbol is enabled, Kbuild includes `adpll.o`.
2. On TI81xx SoCs it defaults on automatically.
3. `COMPILE_TEST` makes it available outside the native architecture.

## Dependencies
- Kconfig infrastructure and the OMAP2+ architecture family.

## Integration Points
- Connects directly to `drivers/clk/ti/Makefile`.
- Separates the ADPLL driver from the large `CONFIG_ARCH_OMAP2PLUS` object lists, because `adpll.c` is controlled by its own symbol.

## Risks
- The standalone symbol can compile the ADPLL driver in configurations where the rest of TI clock support is absent, so the implementation must not assume broader OMAP objects are built.
- Default-on behavior for TI81xx means regressions here affect common SoC builds quickly.

## Test/Build Signals
- Main signal is successful compilation with the symbol enabled on both native and `COMPILE_TEST` builds.
- No runtime tests or KUnit coverage are declared.
