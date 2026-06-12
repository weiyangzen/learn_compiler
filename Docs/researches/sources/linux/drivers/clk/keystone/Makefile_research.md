# Research: sources/linux/drivers/clk/keystone/Makefile

## Purpose
This Makefile maps the Keystone/TI clock Kconfig symbols to their implementation objects. It groups the direct-register Keystone PSC and PLL drivers under `COMMON_CLK_KEYSTONE` and keeps the TI SCI and TI syscon clock providers as independently selectable objects.

## Important APIs and data structures
- `obj-$(CONFIG_COMMON_CLK_KEYSTONE) += pll.o gate.o` expresses the classic Keystone local clock controller stack.
- `obj-$(CONFIG_TI_SCI_CLK) += sci-clk.o` selects the firmware-mediated SCI provider.
- `obj-$(CONFIG_TI_SYSCON_CLK) += syscon-clk.o` selects the syscon/regmap gate provider.

## Control flow
- Kbuild evaluates the enabled config symbols and pulls in the corresponding objects.
- The split object lists mirror the architectural split in `Kconfig`: local MMIO clock blocks versus firmware or syscon mediated control.

## Dependencies
- Kbuild and the matching symbols declared in `keystone/Kconfig`.
- The source files in the same directory.

## Integration points
- This file is the compilation bridge for all Keystone/TI clock providers covered by this work item.
- It implicitly documents which files form the legacy Keystone stack (`pll.o` + `gate.o`) and which stand alone.

## Risks
- As with any small Kbuild file, symbol or filename drift is the primary risk.
- Because `pll.o` and `gate.o` are bundled together under one symbol, build configurations cannot currently select one without the other.

## Test/build signals
- Build signal is whether the expected object files appear in the final link for a given config.
- There are no runtime semantics here beyond successful compilation and linkage of the selected driver sets.
