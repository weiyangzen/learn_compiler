# Research: sources/llvm-project/lldb/source/Plugins/ExpressionParser/Clang/CppModuleConfiguration.h

## Purpose

`CppModuleConfiguration.h` declares the configuration object that records include directories and imported module names for C++ module-backed expression parsing.

## Important APIs and Data Structures

- `CppModuleConfiguration` owns discovered C/C++ include roots, Clang resource include path, final include directory list, and module names.
- Nested `SetOncePath` records paths that must be unique.
- `CppModuleConfiguration(const FileSpecList &, const llvm::Triple &)` analyzes support files.
- `hasValidConfig()`, `GetIncludeDirs()`, and `GetImportedModules()` expose the result.

## Control flow

Callers construct a configuration from debug support files and target triple, then check/use the derived include paths and imported modules. A default-constructed configuration is invalid and empty.

## Dependencies

The header depends on LLDB `FileSpecList`, LLVM regex/triple-related declarations through implementation, and standard strings/vectors.

## Integration points

`ClangUserExpression` uses this as the result of module-support analysis before parsing expressions with imported `std`.

## Risks

The object encodes a narrow import model focused on the top-level `std` module. The validity model requires specific filesystem evidence and unique include roots.

## Test/Build Signals

Signals include valid configurations producing non-empty include dirs and `std`, invalid configurations producing empty lists, and no stale references from returned `ArrayRef` values while the object remains alive.
