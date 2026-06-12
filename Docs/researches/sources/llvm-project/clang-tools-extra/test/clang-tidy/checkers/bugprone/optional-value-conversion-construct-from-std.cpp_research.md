# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/bugprone/optional-value-conversion-construct-from-std.cpp

## Purpose
This C++17 test checks `bugprone-optional-value-conversion` for factory-style construction from standard helpers that produce optionals or pointers to optionals.

## Important APIs and Data Structures
The file defines minimal `std::optional`, `std::move`, smart pointer templates, `initializer_list`, `make_unique`, `make_shared`, and `make_optional`. The relevant value source is global `std::optional<int> opt` and its `value()` result.

## Control Flow
The invalid section passes `opt.value()` into `make_unique<std::optional<int>>`, an alias of that type, `make_shared<std::optional<int>>`, and untyped `make_optional`. The valid section constructs a non-optional `A` or explicitly asks `make_optional<int>`.

## Dependencies
It depends on C++17-or-later mode and local stand-ins for standard templates.

## Integration Points
It integrates the optional-value-conversion checker with template argument deduction and standard factory call recognition.

## Risks
Risks include confusing construction of `optional<T>` from `T` with legitimate construction of a non-optional wrapper, or missing aliases of `std::optional<int>`.

## Test/Build Signals
Signals are diagnostics only in the invalid section, all with the optional-to-value-and-back warning text.
