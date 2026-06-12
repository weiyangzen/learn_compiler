# Research: sources/linux/drivers/thermal/st/Kconfig

## Purpose
Defines configuration options for STMicroelectronics thermal drivers, including the shared STi thermal core, the STi memory-mapped frontend, and the STM32 thermal driver.

## Important APIs/data structures
- `CONFIG_ST_THERMAL` builds the shared STi thermal core support.
- `CONFIG_ST_THERMAL_MEMMAP` selects `ST_THERMAL` and builds the memory-mapped STi frontend.
- `CONFIG_STM32_THERMAL` builds STM32 thermal framework support.

## Control flow
- Kconfig selection controls the adjacent ST Makefile object list.
- `ST_THERMAL_MEMMAP` automatically selects the common core because `st_thermal_memmap.c` calls exported APIs from `st_thermal.c`.
- `STM32_THERMAL` depends on `MACH_STM32MP157` and defaults to yes for that platform.

## Dependencies
- STi core/frontend depend on broader thermal subsystem and platform driver support.
- STM32 support depends explicitly on `MACH_STM32MP157`.
- Runtime dependencies in sources include clocks, MMIO, IRQs, thermal OF, and hwmon helpers.

## Integration points
- Feeds `sources/linux/drivers/thermal/st/Makefile`.
- Provides build switches for both reusable STi core/frontend architecture and standalone STM32 DTS driver.

## Risks
- `ST_THERMAL` by itself builds only the core routines and no platform frontend unless another object uses it.
- STM32 support is tightly gated to a specific machine config, which limits compile coverage outside that platform.

## Test/build signals
- Enabling `ST_THERMAL_MEMMAP` should also build `st_thermal.o`.
- Enabling `STM32_THERMAL` on STM32MP157 should build `stm_thermal.o`.
- Kbuild/link errors would reveal missing core selection or platform dependencies.
