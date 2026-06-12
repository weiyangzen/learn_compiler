# Research: sources/linux/tools/testing/cxl/cxl_core_exports.c

## Purpose

`cxl_core_exports.c` exports CXL core symbols that are only needed by the cxl_test environment. It makes internal core state callable from test modules.

## Important APIs/Data Structures

The file includes `cxl.h` for CXL core declarations. `EXPORT_SYMBOL_NS_GPL(cxl_num_decoders_committed, "CXL")` exports the decoder commit counter helper in the CXL namespace.

## Control Flow

There is no runtime control flow beyond the module export declaration.

## Dependencies

It depends on CXL core headers and kernel symbol namespace export support.

## Integration Points

`Kbuild` links this object into the mocked `cxl_core` module so nested test modules can reference `cxl_num_decoders_committed`.

## Risks

Exporting test-only symbols can mask layering violations if copied into production paths. The symbol name and namespace must stay synchronized with the CXL core implementation.

## Test/Build Signals

Successful module linking of cxl_test components that reference the symbol is the main signal. Namespace import errors would indicate missing or mismatched `MODULE_IMPORT_NS("CXL")` on consumers.
