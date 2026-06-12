# Research: sources/linux/tools/testing/cxl/test/Kbuild

## Purpose

`tools/testing/cxl/test/Kbuild` builds the cxl_test emulation modules that back the top-level mocked CXL driver stack.

## Important APIs/Data Structures

`ccflags-y` adds CXL driver and core include paths. Module targets are `cxl_test.o`, `cxl_mock.o`, `cxl_mock_mem.o`, and `cxl_translate.o`. `cxl_test-y` includes `cxl.o` and `hmem_test.o`; `cxl_mock-y` includes `mock.o`; `cxl_mock_mem-y` includes `mem.o`. It filters missing-prototype and missing-declaration warnings from `KBUILD_CFLAGS`.

## Control Flow

Kbuild compiles each emulation module from its listed object files as part of the parent `obj-m += test/` descent.

## Dependencies

It depends on the kernel module build system and CXL headers. The modules also depend on the top-level CXL Kbuild wrapping symbols so production code calls into these mock implementations.

## Integration Points

This is the build entry for the topology module (`cxl.c`), wrapper registry (`mock.c`), mock mailbox/memory device (`mem.c`), address translation tests, and optional hmem test device.

## Risks

The warning filter can hide new declaration mismatches. Module splits must remain aligned with exported symbols and `MODULE_IMPORT_NS()` declarations in the source files.

## Test/Build Signals

Successful build produces the four emulation modules. Link errors reveal missing exports, namespace imports, or changed CXL core APIs.
