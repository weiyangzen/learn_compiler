# Research: sources/linux/drivers/thermal/st/Makefile

## Purpose
Maps ST thermal Kconfig symbols to compiled objects for the shared STi core, STi memory-mapped frontend, and STM32 thermal driver.

## Important APIs/data structures
- `obj-$(CONFIG_ST_THERMAL) := st_thermal.o`
- `obj-$(CONFIG_ST_THERMAL_MEMMAP) += st_thermal_memmap.o`
- `obj-$(CONFIG_STM32_THERMAL) += stm_thermal.o`

## Control flow
- Kbuild includes the shared core when `CONFIG_ST_THERMAL` is enabled.
- The memmap frontend is built when `CONFIG_ST_THERMAL_MEMMAP` is enabled and depends on core symbols.
- The STM32 driver is independent of the STi core object.

## Dependencies
- Driven by `st/Kconfig`.
- `st_thermal_memmap.o` depends on exported functions and PM ops from `st_thermal.o`.
- `stm_thermal.o` depends on its own platform/thermal/clock/IRQ APIs.

## Integration points
- Connects ST thermal source files into the Linux thermal subsystem build.
- Preserves a split between common STi logic and hardware access frontends.

## Risks
- The `:=` assignment for `CONFIG_ST_THERMAL` should remain first and singular; adding more core objects would require converting to a composite object or additional `+=`.
- If `ST_THERMAL_MEMMAP` stopped selecting `ST_THERMAL`, link errors would occur.

## Test/build signals
- Build each Kconfig symbol as built-in and module to verify object inclusion.
- Link success of `st_thermal_memmap.o` proves exported core symbols are available.
