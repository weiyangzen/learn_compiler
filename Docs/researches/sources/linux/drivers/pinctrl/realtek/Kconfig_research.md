# Research: sources/linux/drivers/pinctrl/realtek/Kconfig

## Purpose
This Kconfig file declares build configuration symbols for the Realtek DHC pin controller family. It provides a shared core driver symbol and SoC-specific symbols for RTD1619B, RTD1319D, RTD1315E, and RTD1625 pinctrl drivers.

## Important APIs/Data Structures
- `CONFIG_PINCTRL_RTD` is the tristate core symbol for the Realtek DHC pin controller driver.
- `CONFIG_PINCTRL_RTD` depends on `ARCH_REALTEK` and selects `PINMUX`, `GENERIC_PINCONF`, and `REGMAP_MMIO`.
- `CONFIG_PINCTRL_RTD1619B`, `CONFIG_PINCTRL_RTD1319D`, `CONFIG_PINCTRL_RTD1315E`, and `CONFIG_PINCTRL_RTD1625` are tristate SoC-specific symbols that depend on `PINCTRL_RTD`.
- The RTD1625 entry includes help text describing pin multiplexing, GPIO enabling, and generic pin configuration support.

## Control Flow
There is no runtime control flow. During kernel configuration, Kconfig evaluates dependencies, default values, and selected symbols, then exports the resulting `CONFIG_PINCTRL_RTD*` values to Kbuild.

## Dependencies
- Depends on Kconfig infrastructure and a visible/enabled `ARCH_REALTEK` platform.
- Selects shared kernel subsystems required by `pinctrl-rtd.c`: pinmux support, generic pinconf support, and MMIO regmap support.
- The SoC-specific symbols require the shared core symbol so their object files can call `rtd_pinctrl_probe()` and use shared PM ops.

## Integration Points
- `sources/linux/drivers/pinctrl/realtek/Makefile` consumes these symbols to build `pinctrl-rtd.o` and the SoC-specific objects.
- SoC-specific drivers include shared Realtek descriptor definitions from `pinctrl-rtd.h` and call into the core enabled by `PINCTRL_RTD`.
- Defconfig and menuconfig users select these symbols to include Realtek pin controller support.

## Risks
- All listed symbols default to `y`, so Realtek builds may include several SoC-specific drivers unless configs override them.
- If a SoC symbol is enabled without the matching source file or Makefile object, the build fails or the driver is absent.
- The RTD1625 help text lacks a final newline in the checked file display, which is minor but can be a formatting signal.
- No help text is present for RTD1619B, RTD1319D, or RTD1315E, making configuration less self-documenting.

## Test/Build Signals
- Build signal: with `ARCH_REALTEK=y`, enabling `PINCTRL_RTD` should select `PINMUX`, `GENERIC_PINCONF`, and `REGMAP_MMIO`.
- Object selection signal: enabling each SoC symbol should result in the corresponding Makefile object being built.
- Configuration signal: disabling `PINCTRL_RTD` should hide or disable the dependent SoC-specific symbols.
- Failure signals include unmet dependency messages, missing Kbuild targets, or unresolved symbols from SoC drivers when the core is not built.
