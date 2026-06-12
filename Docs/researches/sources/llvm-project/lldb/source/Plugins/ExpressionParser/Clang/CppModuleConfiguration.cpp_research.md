# Research: sources/llvm-project/lldb/source/Plugins/ExpressionParser/Clang/CppModuleConfiguration.cpp

## Purpose

`CppModuleConfiguration.cpp` infers include directories and module imports needed to use the libc++ `std` Clang module while evaluating expressions.

## Important APIs and Data Structures

- `SetOncePath::TrySet(...)` records a path once and invalidates on conflicting values.
- `getTargetIncludePaths(...)` guesses target-specific `/usr/include/...` directories from an LLVM triple.
- `guessIncludePath(...)` extracts include roots from support-file paths.
- `analyzeFile(...)` recognizes libc++ and C include directories.
- `hasValidConfig()` validates required headers/module maps.
- The constructor fills `m_include_dirs` and `m_imported_modules`.

## Control flow

The constructor scans support files from the debug context. Each file may set libc++ include, target libc++ include, C include, or target C include paths. If scanning sees conflicting one-time paths, configuration becomes invalid. A valid configuration must have C and C++ include roots and must contain `stdio.h`, libc++ `module.modulemap`, and `vector`. It then appends the Clang resource include directory and records `std` as the module to import.

## Dependencies

This file depends on `ClangHost`, LLDB `FileSystem`, `FileSpecList`, LLVM regex/path/triple utilities, and `std::optional`.

## Integration points

`ClangUserExpression` uses this class when the target requests `std` module imports. The computed include directories are passed to `ClangExpressionParser`, and imported modules are injected into expression source wrappers.

## Risks

Path inference is Unix/libc++-specific and may not apply to all standard-library layouts. `SetOncePath` invalidates on conflicting paths, so mixed support-file sets can disable module import. Filesystem checks intentionally avoid enabling modules when the installation looks incomplete.

## Test/Build Signals

Signals include expression evaluation with `target.import-std-module` enabled, correct include ordering, successful detection from compile-unit and external-module support files, and graceful invalid configuration when libc++ module maps or C headers are absent.
