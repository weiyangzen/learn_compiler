# Research: sources/linux/tools/testing/nvdimm/Kbuild

## Purpose
This Kbuild file composes the nvdimm test modules from real driver objects plus test-specific replacement objects. It also links selected symbols with `--wrap` so tests can intercept I/O mapping, resource management, ACPI evaluation, and memremap behavior.

## Important APIs/data structures
- `ldflags-y` adds wrappers for `ioremap*`, `memremap*`, `devm_*`, resource request/release, `insert_resource`, `remove_resource`, and ACPI evaluate functions.
- Source roots `DRIVERS`, `NVDIMM_SRC`, `ACPI_SRC`, and `DAX_SRC` map module object lists to real driver directories.
- Module objects include `libnvdimm.o`, `nd_pmem.o`, `nd_btt.o`, `nd_e820.o`, `nfit.o`, `dax.o`, `device_dax.o`, and `dax_pmem.o`.
- Test objects such as `*_test.o`, `pmem-dax.o`, `dax-dev.o`, and `config_check.o` are appended to real driver object lists.

## Control flow
Kbuild evaluates configuration symbols to decide which modules and component objects to build. At link time, `--wrap` redirects calls from real driver objects to test wrapper functions, primarily implemented under `test/iomap.c`.

## Dependencies
The file depends on kernel Kbuild, module configuration symbols for libnvdimm, pmem, BTT, ACPI NFIT, DAX, and devdax, and include paths for `drivers/nvdimm` and `drivers/acpi/nfit`.

## Integration points
This is the main integration layer between production nvdimm/DAX driver code and the nfit test harness. `obj-m += test/` builds the nested test support modules described by `test/Kbuild`.

## Risks
Wrapper lists and object lists must stay aligned with the functions used by the driver code. If a wrapped symbol is renamed, made static, or called through a new path not listed here, the test harness may miss the interception. Configuration assumptions are enforced later by `config_check.c`.

## Test/build signals
Build success means the selected production objects, test objects, include paths, and wrapped symbols link as modules. Linker errors around `__wrap_*` or `__real_*`-style symbols indicate wrapper drift.
