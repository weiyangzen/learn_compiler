# Research: sources/linux/drivers/clk/tegra/Makefile

## Purpose
Declares the Tegra clock-driver object composition and ties optional objects to SoC and feature Kconfig symbols.

## Important APIs/data structures
- `obj-y` lines for always-built Tegra clock components such as `clk-dfll.o`, `clk-divider.o`, `clk-periph*.o`, and `clk-pll*.o`.
- Conditional `obj-$(CONFIG_...)` entries for SoC-specific and feature-specific clock files.

## Control flow
There is no runtime logic. During Kbuild evaluation, the listed object files are included unconditionally or conditionally depending on selected `CONFIG_` symbols.

## Dependencies
- General Kbuild machinery.
- SoC config symbols like `CONFIG_ARCH_TEGRA_2x_SOC`, `CONFIG_ARCH_TEGRA_210_SOC`.
- Feature symbols like `CONFIG_TEGRA_CLK_DFLL`, `CONFIG_CLK_TEGRA_BPMP`, and `CONFIG_TEGRA124_CLK_EMC`.

## Integration points
- Pulls together the common Tegra clock core (`clk.o`, `clk-device.o`, `clk-pll.o`, etc.).
- Connects `clk-bpmp.o` to `CONFIG_CLK_TEGRA_BPMP`.
- Connects DFLL support to `CONFIG_TEGRA_CLK_DFLL`.

## Risks
- Build composition is spread across many conditional lines, so symbol drift between Kconfig and Makefile can hide missing functionality.
- Some common files are always built, which assumes their internal code handles non-applicable SoCs safely.

## Test/build signals
- `make` output and linked object lists are the primary validation signals.
- No tests live here; successful object selection for the intended Tegra target is the build-time check.
