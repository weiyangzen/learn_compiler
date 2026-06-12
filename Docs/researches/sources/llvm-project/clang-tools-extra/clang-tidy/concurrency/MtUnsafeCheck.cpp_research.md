# Research: sources/llvm-project/clang-tools-extra/clang-tidy/concurrency/MtUnsafeCheck.cpp

## Purpose
Implements warnings for calls to known MT-unsafe libc/POSIX/glibc functions.

## Important APIs/data structures
Defines large `GlibcFunctions` and `PosixFunctions` name tables, `OptionEnumMapping<FunctionSet>`, helper `hasAnyMtUnsafeNames`, option `FunctionSet`, and call diagnostics.

## Control flow
Construction loads the function-set option. `registerMatchers()` selects calls whose callee name appears in the configured set. `check()` reports `function is not thread safe` at the call.

## Dependencies
Uses AST matchers, clang-tidy option enum mapping, and name tables extracted into the source.

## Integration points
Registered by `ConcurrencyTidyModule.cpp` as `concurrency-mt-unsafe` and compiled by the concurrency CMake target.

## Risks
The function lists are static and platform-policy-sensitive; matching by fully qualified names may miss aliases or wrappers and may include functions that are conditionally safe on some systems.

## Test/build signals
Tests should cover `FunctionSet=posix`, `glibc`, and `any`, plus representative calls from each list and non-listed safe calls.
