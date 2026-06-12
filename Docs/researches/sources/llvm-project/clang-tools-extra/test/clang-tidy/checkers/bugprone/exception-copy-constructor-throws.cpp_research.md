# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/bugprone/exception-copy-constructor-throws.cpp

## Purpose
This test verifies `bugprone-exception-copy-constructor-throws`, which warns when thrown exception objects are not nothrow copy constructible.

## Important APIs/Data Structures
Structs `S` through `Z`, `A` through `E`, `Allocates`, and `OptionallyAllocates` model defaulted, noexcept, throwing, dynamic-exception-spec, member-derived, overload, and allocation-handling copy constructors.

## Control Flow
Function `f` throws each type to check whether the copy constructor is considered safe. Namespace `PR25574` adds a template regression involving virtual destructors and inherited copy construction.

## Dependencies
The test uses `%check_clang_tidy` in C++11/C++14 with `-fcxx-exceptions`.

## Integration Points
It integrates with exception-object analysis, copy-constructor noexcept evaluation, dynamic exception specifications, member copyability, overload resolution between const and non-const copy constructors, and template instantiation safety.

## Risks
The file is intentionally limited to C++11/C++14 due to dynamic exception specs and checker limitations noted in FIXME comments. Noexcept expression evaluation must avoid both false positives and missed throwing copies.

## Test/Build Signals
The `RUN` line invokes the checker with exceptions enabled. Expected warnings appear on throws of `W`, `X`, `Z`, `A`, `C`, `D`, `E`, and `Allocates`.
