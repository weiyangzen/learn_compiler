# Research: sources/linux/arch/arm/plat-orion/Makefile

## Purpose
This Makefile is the build manifest for the legacy Orion ARM platform support objects in `arch/arm/plat-orion`. It selects which source files become part of the platform library and injects the local include directory into compilation.

## Important APIs/data structures
- `ccflags-y := -I$(src)/include` adds the platform-local headers under `include/plat`.
- `orion-gpio-$(CONFIG_GPIOLIB) += gpio.o` makes GPIO support conditional on the generic GPIO library.
- `obj-$(CONFIG_PLAT_ORION_LEGACY) += irq.o pcie.o time.o common.o mpp.o`
- `obj-$(CONFIG_PLAT_ORION_LEGACY) += $(orion-gpio-y)` pulls in `gpio.o` only when both legacy Orion support and `CONFIG_GPIOLIB` are enabled.

## Control flow
- Kbuild evaluates configuration symbols and turns these variables into object inclusion decisions.
- The file effectively creates two gates:
  - the platform-wide `CONFIG_PLAT_ORION_LEGACY` gate for common platform code
  - the narrower `CONFIG_GPIOLIB` gate for `gpio.o`
- Header search path setup happens before any of the listed C files are compiled.

## Dependencies
- Depends on Kbuild variable expansion semantics.
- Depends on headers under `sources/linux/arch/arm/plat-orion/include`.
- Coordinates the build of the listed implementation files `irq.c`, `pcie.c`, `time.c`, `common.c`, `mpp.c`, and conditionally `gpio.c`.

## Integration points
- The Makefile is the integration layer between Kconfig feature selection and the actual platform objects.
- `gpio.c` is intentionally decoupled from the rest of the platform code so Orion can build without GPIOLIB support.
- The include path setting is required for source files that include headers as `<plat/...>`.

## Risks
- A missing or wrong `ccflags-y` entry would break all `<plat/...>` includes at compile time.
- If `CONFIG_GPIOLIB` and call-site expectations diverge, code may assume GPIO helpers exist when `gpio.o` was not built.
- The file does not encode higher-level dependencies explicitly; correctness relies on Kconfig selecting compatible symbols.

## Test/build signals
- The primary build signal is whether Kbuild produces the expected object list for a configuration.
- Useful matrix:
  - `CONFIG_PLAT_ORION_LEGACY=n`: none of these objects should build
  - `CONFIG_PLAT_ORION_LEGACY=y`, `CONFIG_GPIOLIB=n`: all but `gpio.o`
  - `CONFIG_PLAT_ORION_LEGACY=y`, `CONFIG_GPIOLIB=y`: full set including `gpio.o`
- Include-path regressions are caught immediately by compile failures in files that use `<plat/common.h>`, `<plat/irq.h>`, and related headers.
