# Research: sources/linux/tools/testing/cxl/test/mock.c

## Purpose

`test/mock.c` is the wrapper dispatch layer for cxl_test. It registers mock operation tables and implements `__wrap_*` functions used by linker wrapping so production CXL code can call into mock behavior when appropriate.

## Important APIs/Data Structures

A global `mock` list stores registered `struct cxl_mock_ops` instances. `DEFINE_STATIC_SRCU(cxl_mock_srcu)` protects iteration over registered ops. `register_cxl_mock_ops()`, `unregister_cxl_mock_ops()`, `get_cxl_mock_ops()`, and `put_cxl_mock_ops()` manage operation tables. Wrapper functions cover ACPI device-node checks, CEDT parsing, ACPI integer evaluation, HMAT cache size, PCI root lookup, NVDIMM bus registration, CXL decoder setup, media readiness, dport creation, CDAT parsing, resource intersection, soft reserve checks, and hmem resource walking.

## Control Flow

Production calls redirected by `--wrap` enter the corresponding `__wrap_*` function. Each wrapper acquires a mock ops table, tests whether the relevant object belongs to the mock topology, dispatches to mock callbacks when it does, otherwise falls back to `__real_*` behavior, then releases the SRCU read-side reference.

## Dependencies

The file depends on linker wrapping configured in the parent Kbuild, `mock.h`, ACPI/CXL/NVDIMM/HMAT/resource APIs, SRCU, lists, and exported-symbol support.

## Integration Points

`cxl.c` registers the mock ops consumed here. Top-level mocked CXL modules are linked with `--wrap` so their calls pass through this dispatch layer. `mock_acpi.c` also uses the exported mock-ops accessors.

## Risks

Each wrapper must faithfully preserve real behavior for non-mock objects. Missing wrappers lead to production calls bypassing the mock layer. SRCU index handling must be balanced. Fallback to real functions can have side effects if mock detection is wrong.

## Test/Build Signals

Link success confirms wrapped symbols are defined. Runtime success is seen when mock devices use callbacks while real devices still use real functions. Namespace exports/imports for ACPI and CXL must resolve cleanly.
