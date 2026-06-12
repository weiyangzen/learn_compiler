# Research: sources/linux/drivers/pinctrl/realtek/Makefile

## Purpose
This Makefile maps Realtek DHC pinctrl Kconfig symbols to the object files that Kbuild should compile. It builds the shared Realtek pinctrl core and the individual SoC data drivers.

## Important APIs/Data Structures
- `obj-$(CONFIG_PINCTRL_RTD) += pinctrl-rtd.o` builds the shared core implementation.
- `obj-$(CONFIG_PINCTRL_RTD1619B) += pinctrl-rtd1619b.o` builds the RTD1619B data driver.
- `obj-$(CONFIG_PINCTRL_RTD1319D) += pinctrl-rtd1319d.o` builds the RTD1319D data driver.
- `obj-$(CONFIG_PINCTRL_RTD1315E) += pinctrl-rtd1315e.o` builds the RTD1315E data driver.
- `obj-$(CONFIG_PINCTRL_RTD1625) += pinctrl-rtd1625.o` builds the RTD1625 data driver.

## Control Flow
There is no runtime control flow. Kbuild evaluates each `obj-$(CONFIG_...)` assignment after configuration and adds the selected object files to the build as built-in or module objects.

## Dependencies
- Depends on Kbuild variable expansion for `obj-y` and `obj-m` style entries.
- Depends on `Kconfig` declaring the referenced `CONFIG_PINCTRL_RTD*` symbols.
- Depends on the corresponding `.c` files existing in the Realtek pinctrl directory.

## Integration Points
- Connects `Kconfig` selections to compilation units in `sources/linux/drivers/pinctrl/realtek/`.
- Ensures SoC data files can link with the shared `pinctrl-rtd.o` core when their Kconfig dependencies are satisfied.
- Integrates the Realtek directory into the parent kernel pinctrl build.

## Risks
- A misspelled config symbol or object name silently omits the intended driver or causes a build target failure.
- SoC-specific objects depend on shared exported helpers from `pinctrl-rtd.o`; Kconfig must continue to enforce that dependency.
- There are no aggregate objects or ordering comments, so adding new SoCs requires careful updates to both Kconfig and this Makefile.

## Test/Build Signals
- Build signal: each enabled `CONFIG_PINCTRL_RTD*` symbol should produce the matching object without "No rule to make target" errors.
- Link signal: SoC object files should resolve shared symbols such as `rtd_pinctrl_probe` and `realtek_pinctrl_pm_ops`.
- Configuration signal: toggling one SoC symbol should include or exclude only that SoC object while preserving the shared core when required.
