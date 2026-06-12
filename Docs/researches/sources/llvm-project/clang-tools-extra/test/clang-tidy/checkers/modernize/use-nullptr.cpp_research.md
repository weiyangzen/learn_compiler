# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/modernize/use-nullptr.cpp

## Purpose
This comprehensive macro and template regression test exercises `modernize-use-nullptr` in complex C++ source-location and type contexts.

## Important APIs/Data Structures
The file defines `std::nullptr_t`, side-effecting `make_null`, macro expansions containing `NULL` or `0`, template `pear<T>`, assertion-like macros, initializer macros, and many pointer-use patterns.

## Control Flow
The check runs with configured null macros `MY_NULL,NULL`. It should replace null literals spelled in safe user code and macro arguments, avoid literals buried inside macro definitions when unsafe, and preserve side-effecting expressions.

## Dependencies
It depends on `<cstddef>`, macro expansion location tracking, template instantiation context, Clang implicit cast analysis, and FileCheck.

## Integration Points
This file heavily exercises the check's integration with preprocessor spelling locations, user-configured null macros, template-dependent pointer assignments, and nested macro invocations.

## Risks
Main risks are unsafe macro rewrites, replacing a macro argument used both as pointer and integer, dropping casts with semantic meaning, or failing to rewrite safe macro arguments.

## Test/Build Signals
Passing requires exact diagnostics and fixes for safe null pointer constants, no edits for unsafe macro-definition internals, and preserved behavior for side-effecting `make_null` calls.
