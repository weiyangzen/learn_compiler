# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/modernize/use-transparent-functors.cpp

## Purpose
This file tests `modernize-use-transparent-functors`, which prefers transparent standard function objects such as `std::less<>` over typed forms such as `std::less<int>` when the language mode supports them.

## Important APIs/Data Structures
The file mocks parts of namespace `std`: `set`, `set2`, `find_if`, `sort`, `iterator`, and `string`. It exercises `std::less<int>`, unqualified `less<int>`, `std::logical_not<bool>`, and aliases such as `my_set` and `my_less`.

## Control Flow
The test logic is in `main` and in a derived `ImplicitTypeLoc` constructor. It declares containers, nested container types, algorithm calls, aliases, and a base-class type location. Convertible typed functors should be rewritten to empty template argument lists; intentionally non-equivalent comparisons such as `std::less<std::string>` for `char *` remain unchanged.

## Dependencies
The RUN line invokes `%check_clang_tidy` in C++14-or-later mode. The source includes `<functional>` and `<memory>` and uses local mocks to keep the test self-contained.

## Integration Points
The file integrates with type-location rewriting in template arguments, constructor expressions, alias declarations, nested template arguments, and implicit base-specifier type locations.

## Risks
A risky regression would rewrite typed functors where the comparison type is semantically meaningful, such as `std::less<std::string>` for pointer keys. Another risk is missing nested or aliased functor type locations.

## Test/Build Signals
`CHECK-MESSAGES` expect warnings at typed functor locations, and `CHECK-FIXES` verify replacement with `less<>` where safe. The absence of diagnostics for already-transparent and semantically typed cases is also part of the signal.
