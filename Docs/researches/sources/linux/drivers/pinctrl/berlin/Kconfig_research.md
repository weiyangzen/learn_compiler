# Research: sources/linux/drivers/pinctrl/berlin/Kconfig

## Purpose
This Kconfig fragment defines build-time selection for the Marvell/Synaptics Berlin-family pinctrl drivers. It gates the menu to Berlin architectures or compile-test builds, provides the hidden common core symbol, and defines SoC-specific options for AS370, BG2, BG2CD, BG2Q, and BG4CT.

## Important APIs/Data Structures
The key symbols are `PINCTRL_BERLIN`, `PINCTRL_AS370`, `PINCTRL_BERLIN_BG2`, `PINCTRL_BERLIN_BG2CD`, `PINCTRL_BERLIN_BG2Q`, and `PINCTRL_BERLIN_BG4CT`. The common symbol selects `PINMUX` and `REGMAP_MMIO`. SoC symbols depend on `OF` and select the common core.

## Control Flow
Kconfig evaluation enters this block only when `ARCH_BERLIN` or `COMPILE_TEST` is enabled. BG2/BG2CD/BG2Q default from their machine symbols, while AS370 and BG4CT are user-visible boolean prompts. Selecting any SoC option also selects `PINCTRL_BERLIN`, which causes the common implementation to be built by the Makefile.

## Dependencies
The fragment depends on architecture symbols, `COMPILE_TEST`, device tree support, and the pinctrl/regmap subsystems selected by `PINCTRL_BERLIN`. It has no runtime code but controls whether the listed C sources participate in the kernel build.

## Integration Points
The Makefile consumes these config symbols to include `berlin.o` and the SoC-specific object files. The SoC drivers then match compatible strings and call the shared Berlin probe helpers.

## Risks
Because `PINCTRL_BERLIN` is hidden, missing `select PINCTRL_BERLIN` in a SoC option would silently omit the common core. The `def_bool MACH_*` entries tie legacy SoC support to machine symbols, while AS370 and BG4CT rely on explicit user or defconfig selection. Compile-test coverage depends on `COMPILE_TEST` being enabled.

## Test/Build Signals
Expected build signals are `berlin.o` plus the selected SoC object appearing in the build. Kconfig checks should verify that each SoC option selects `PINCTRL_BERLIN`, depends on `OF`, and remains reachable under `COMPILE_TEST`.
