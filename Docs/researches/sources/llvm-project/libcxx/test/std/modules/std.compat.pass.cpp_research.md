# Research: sources/llvm-project/libcxx/test/std/modules/std.compat.pass.cpp

## Purpose
Minimal C++20 module smoke test for importing `std.compat`.

## Important APIs/Data Structures
- `import std.compat;` and global `::strlen` made available through the compatibility module.

## Control Flow
- Imports the module and returns success only if `::strlen("Hello modular world") == 19`.

## Dependencies
- Depends on the generated `std.compat` module dependency rather than textual includes.

## Integration Points
- Validates libc++ standard library module build/import plumbing for the compatibility module.

## Risks
- Requires C++20 module support and excludes GCC, older standards, Apple Clang 17, and Clang modules mode.

## Test/Build Signals
- Lit/build directives in the file: UNSUPPORTED: c++03, c++11, c++14, c++17; UNSUPPORTED: gcc; XFAIL: has-no-cxx-module-support; XFAIL: apple-clang-17; ADDITIONAL_COMPILE_FLAGS: -fno-modules; MODULE_DEPENDENCIES: std.compat.
- Primary compile dependencies/imports: import std.compat.
- Runtime return code after successful module import is the signal.
