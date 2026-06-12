# Research: sources/linux/drivers/clk/ti/Makefile

## Purpose
This Makefile is the build map for TI common clock support. It assembles shared TI clock helpers and the SoC-specific clock-init files for OMAP2/3/4/5, AM33xx, AM43xx, TI81xx, DRA7xx, and the standalone ADPLL driver.

## Important APIs/Data Structures
- Common object bundle `clk-common` collects reusable helpers such as `dpll.o`, `divider.o`, `gate.o`, `mux.o`, `apll.o`, and `clkctrl.o`.
- Conditional `obj-*` lines choose SoC-specific init files such as `clk-2xxx.o`, `clk-33xx.o`, `clk-3xxx.o`, `clk-44xx.o`, and `clk-54xx.o`.
- `obj-$(CONFIG_COMMON_CLK_TI_ADPLL) += adpll.o` keeps the ADPLL driver under its own symbol.

## Control Flow
Build-time flow depends on architecture symbols:
1. When `CONFIG_ARCH_OMAP2PLUS=y`, the shared TI subtree objects become eligible.
2. Individual SoC symbols pull in the common helpers plus their platform-specific init files.
3. `adpll.o` is independent and can build even outside the main `ARCH_OMAP2PLUS` branch through its own config.

## Dependencies
- Kernel Kbuild.
- Many architecture and SoC config symbols such as `CONFIG_ARCH_OMAP2`, `CONFIG_SOC_AM33XX`, `CONFIG_ARCH_OMAP4`, and `CONFIG_SOC_OMAP5`.

## Integration Points
- This file is the hub that ties all listed TI source files into actual builds.
- It shows which helpers are shared versus which files are pure SoC-data/init shims.
- The separation of `clk-common` from SoC lists explains why files like `apll.c` and `autoidle.c` are reused across multiple platforms.

## Risks
- Changes to `clk-common` affect many SoC builds at once.
- The nested config matrix is easy to break when adding or moving source files because one Makefile line can silently drop support for an SoC family.

## Test/Build Signals
- The most important signal is matrix compilation across OMAP2/3/4/5, AM33xx, AM43xx, TI81xx, and DRA7xx configurations.
- There are no tests here; the file’s job is successful object selection and linkage.
