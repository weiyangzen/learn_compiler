# Research: sources/linux/tools/testing/nvdimm/test/Kbuild

## Purpose
This nested Kbuild file builds the nfit test support modules, including the synthetic nfit/ndtest module and the I/O mapping wrapper module.

## Important APIs/data structures
- Include paths point at `drivers/nvdimm` and `drivers/acpi/nfit`.
- `obj-m += nfit_test.o` and `obj-m += nfit_test_iomap.o` define support modules.
- If `CONFIG_ACPI_NFIT` is modular, `nfit_test-y := nfit.o` and `ndtest.o` is built separately; otherwise `nfit_test-y := ndtest.o`.
- `nfit_test_iomap-y := iomap.o` builds the wrapper implementation.

## Control flow
Kbuild conditionals choose whether the primary nfit test module is backed by `nfit.o` or `ndtest.o`, then compile `iomap.o` into a separate support module.

## Dependencies
It depends on kernel Kbuild, the parent nvdimm test build, ACPI NFIT configuration, and local sources `nfit.o`, `ndtest.o`, and `iomap.o`.

## Integration points
The parent `Kbuild` includes this directory via `obj-m += test/`. The `nfit_test_iomap` module provides wrapper functions required by the parent link flags.

## Risks
The module composition changes depending on `CONFIG_ACPI_NFIT`, so test loading expectations must match the active configuration. Missing local objects or include-path drift will fail the module build.

## Test/build signals
Successful build emits `nfit_test` and `nfit_test_iomap` modules. Kbuild errors indicate configuration mismatch, missing objects, or incompatible driver headers.
