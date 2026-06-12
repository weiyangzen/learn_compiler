# Research: sources/llvm-project/lldb/packages/Python/lldbsuite/test/make/test_common.h

## Purpose

`test_common.h` is force-included by most LLDB test builds to provide cross-platform export/import and function-name macros.

## Important APIs and Data Structures

- `LLDB_DYLIB_EXPORT` maps to `__declspec(dllexport)` on Windows and empty elsewhere.
- `LLDB_DYLIB_IMPORT` maps to `__declspec(dllimport)` on Windows and empty elsewhere.
- `LLDB_TEST_API` selects export when `COMPILING_LLDB_TEST_DLL` is defined and import otherwise.
- `LLVM_PRETTY_FUNCTION` maps to `__FUNCSIG__` on Windows and to itself elsewhere.

## Control Flow

The preprocessor selects Windows-specific declaration attributes or empty definitions. `Makefile.rules` adds `-DCOMPILING_LLDB_TEST_DLL` while compiling dylib objects, which flips `LLDB_TEST_API` from import to export.

## Dependencies

The header has no include dependencies. It depends only on platform and build macros such as `_WIN32`, `_WIN64`, and `COMPILING_LLDB_TEST_DLL`.

## Integration Points

It is injected by `Makefile.rules` unless `NO_TEST_COMMON_H` is set, making these macros available to C and C++ test fixtures without explicit includes.

## Risks

The non-Windows `LLVM_PRETTY_FUNCTION` definition is self-referential, so it assumes another definition is provided or that tests only rely on it in contexts where the compiler/preprocessor already handles it. Incorrect `COMPILING_LLDB_TEST_DLL` use can invert Windows import/export declarations.

## Test/Build Signals

Windows DLL tests should export symbols marked `LLDB_TEST_API` from dylib objects and import them from consumers. Non-Windows builds should compile without visibility attributes.
