# Research: sources/linux/drivers/reset/hisilicon/Kconfig

## Purpose
This Kconfig file defines build switches for HiSilicon reset controller drivers.

## Important APIs/data structures
The relevant symbols are `COMMON_RESET_HI3660` and `COMMON_RESET_HI6220`, both tristate. Each depends on `ARCH_HISI` or `COMPILE_TEST` and defaults to `ARCH_HISI`.

## Control flow
When the parent reset-controller menu sources this file, each symbol becomes available according to architecture or compile-test conditions. Selected symbols feed the Hisilicon Makefile.

## Dependencies
Dependencies are limited to HiSilicon architecture selection and compile-test support. Runtime dependencies, such as syscon/regmap phandles, are handled in the driver C files.

## Integration points
The symbols map to `hi6220_reset.o` and `reset-hi3660.o` in `drivers/reset/hisilicon/Makefile`.

## Risks
The `COMMON_RESET_*` naming differs from the broader `RESET_*` naming used by many reset drivers, so Makefile and config references must stay consistent.

## Test/build signals
Enable each symbol to build the corresponding HiSilicon driver. `COMPILE_TEST` provides non-HiSilicon build coverage.
