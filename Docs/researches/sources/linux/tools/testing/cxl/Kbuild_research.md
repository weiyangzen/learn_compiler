# Research: sources/linux/tools/testing/cxl/Kbuild

## Purpose

`tools/testing/cxl/Kbuild` builds mocked CXL driver modules for cxl_test. It wraps selected kernel symbols, compiles real CXL driver sources with test flags, and adds mock/test companion objects.

## Important APIs/Data Structures

`ldflags-y += --wrap=...` redirects ACPI, CXL, NVDIMM, HMAT, and resource helper calls to wrappers in the mock layer. `DRIVERS`, `CXL_SRC`, `CXL_CORE_SRC`, and `DAX_HMEM_SRC` point into the kernel driver tree. `ccflags-y` adds CXL include paths and test defines such as `CXL_TEST_ENABLE=1` and `__mock=__weak`. Module targets include `cxl_acpi`, `cxl_pmem`, `cxl_port`, `cxl_mem`, `cxl_core`, `dax_hmem`, and nested `test/` modules.

## Control Flow

Kbuild compiles selected production CXL sources into test-named modules, appends config checks and watermark/test objects, and then descends into `test/` for emulation modules. Conditional objects follow kernel config symbols for tracing, regions, MCE, features, EDAC, RAS, and ATL.

## Dependencies

It depends on the kernel build system, CXL driver sources, DAX hmem source, and kernel configuration options required by `config_check.c`. It also depends on linker support for `--wrap`.

## Integration Points

The Kbuild file is the build glue for the cxl_test suite. It ensures production drivers call mock wrappers while still compiling most real driver logic. Nested modules provide topology, mailbox, and wrapper implementations.

## Risks

Wrapper lists must stay synchronized with production-driver call sites. Conditional CXL core objects can change with config or source evolution. Removing warning flags can hide prototype issues but is needed for reused driver sources in this test context.

## Test/Build Signals

A successful external/module build produces the mocked CXL modules and nested test modules. Link failures often indicate missing wrappers or changed driver symbols. `config_check.c` build-time assertions catch unsupported kernel config combinations.
