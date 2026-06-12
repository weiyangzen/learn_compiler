# Research: sources/llvm-project/lldb/source/Plugins/ExpressionParser/Clang/ClangHost.h

## Purpose

`ClangHost.h` declares the small host-facing API used by LLDB's Clang expression parser to find Clang resource files.

## Important APIs and Data Structures

- `ComputeClangResourceDirectory(FileSpec &lldb_shlib_spec, FileSpec &file_spec, bool verify)` computes a resource directory from the LLDB shared-library location.
- `GetClangResourceDir()` returns the cached process-wide resource directory.
- `FileSpec` is forward declared to keep the header light.

## Control flow

Callers either compute explicitly for a known LLDB library path or ask for the cached global location. The implementation owns platform-specific probing and optional verification.

## Dependencies

The header only depends on LLDB's `FileSpec` declaration in namespace form; implementation details live in the `.cpp`.

## Integration points

Module vendors, C++ module configuration, and Clang parser setup use this API when adding Clang resource include paths or command-line options.

## Risks

The API returns a `FileSpec` even when discovery fails, so callers must verify existence if they require a usable directory. The `verify` argument changes behavior and is relevant to tests versus production discovery.

## Test/Build Signals

Build signals are simple signature compatibility. Runtime signals include non-empty resource paths on normal installs and graceful behavior when no resource directory can be found.
