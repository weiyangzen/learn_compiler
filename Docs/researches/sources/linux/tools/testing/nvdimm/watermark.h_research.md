# Research: sources/linux/tools/testing/nvdimm/watermark.h

## Purpose
`watermark.h` provides small test-only symbol declarations and a macro for generating exported watermark functions. The functions let nfit test modules confirm they are linked against mocked NVDIMM-related modules rather than production base-tree modules.

## Important APIs/Data Structures
- Declared test functions include `pmem_test()`, `libnvdimm_test()`, `acpi_nfit_test()`, `device_dax_test()`, `dax_pmem_test()`, `dax_pmem_core_test()`, and `dax_pmem_compat_test()`.
- `nfit_test_watermark(x)` generates an `x_test()` function that logs a debug message and returns zero, then exports the symbol.

## Control Flow
The generated function is deliberately simple: it emits a debug log naming `KBUILD_MODNAME`, returns `0`, and is exported for other test modules. Modules such as `nfit.c` and `ndtest.c` call these functions during init as linkage checks before registering their fake devices.

## Dependencies
The macro assumes kernel module context with `pr_debug`, `KBUILD_MODNAME`, and `EXPORT_SYMBOL` available. The header has only include guards and no external type dependencies.

## Integration Points
This header integrates the NVDIMM test modules with their mocked dependencies. A missing exported watermark symbol should surface at module load or link time, preventing tests from accidentally binding to non-test implementations.

## Risks
The functions do not validate behavior beyond successful linkage; they are a coarse guard, not a semantic test. If a mocked module exports the symbol but does not provide the expected wrapped behavior, these calls still succeed.

## Test/Build Signals
Successful compilation and module loading with all watermark symbols resolved is the primary signal. The debug message can help confirm which mocked module provided the symbol when dynamic debug is enabled.
