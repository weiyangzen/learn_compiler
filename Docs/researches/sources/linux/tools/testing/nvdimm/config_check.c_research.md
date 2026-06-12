# Research: sources/linux/tools/testing/nvdimm/config_check.c

## Purpose
This file enforces build-time configuration requirements for the nvdimm test harness.

## Important APIs/data structures
- `void check(void)` contains `BUILD_BUG_ON()` assertions.
- Required module configurations include `CONFIG_LIBNVDIMM`, `CONFIG_BLK_DEV_PMEM`, `CONFIG_ND_BTT`, `CONFIG_ND_PFN`, `CONFIG_DEV_DAX`, and `CONFIG_DEV_DAX_PMEM`.
- `CONFIG_ACPI_NFIT` is checked only when enabled, but then it must also be modular.

## Control flow
There is no meaningful runtime behavior. The function exists so every test module that links `config_check.o` triggers compile-time validation of the Kconfig shape.

## Dependencies
It depends on `<linux/bug.h>` for `BUILD_BUG_ON()` and on Kconfig macros such as `IS_MODULE()` and `IS_ENABLED()`.

## Integration points
`Kbuild` appends `config_check.o` to multiple test module object lists, ensuring the same configuration contract applies consistently across nvdimm, pmem, BTT, NFIT, DAX, and devdax test modules.

## Risks
The checks are intentionally strict. Built-in configurations that might work for production code are rejected because this harness expects modules that can be loaded and wrapped.

## Test/build signals
A valid configuration compiles normally. Invalid configurations fail the build with `BUILD_BUG_ON()` diagnostics.
