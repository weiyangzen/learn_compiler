# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/modernize/use-auto-iterator.cpp

## Purpose
This file tests `modernize-use-auto` for iterator declarations. It verifies that explicit standard container iterator types initialized from iterator-returning expressions are replaced by `auto`.

## Important APIs/Data Structures
The fixtures cover `std::array`, `deque`, `forward_list`, `list`, `vector`, `map`, `multimap`, `set`, `multiset`, unordered containers, typedefs to iterator types, reverse iterators, const iterators, and copy-style initialization. Negative cases cover initializer-list initialization, default declarations, and conversions between iterator categories.

## Control Flow
The checker runs in C++11 and C++14 with a use-auto fixture include path. Positive declarations initialized by `.begin()`, `.rbegin()`, and equivalent calls expect warnings and `auto` fixes; later examples test typedef sugar, brace initialization, and declarations that should remain explicit.

## Dependencies
The test depends on `%S/Inputs/use-auto` for minimal container declarations and on the clang-tidy harness. A comment notes that the checker is not currently run in C++17 mode for this test.

## Integration Points
It integrates use-auto matching with standard iterator type recognition, typedef desugaring, const/reverse iterator handling, and initializer syntax. It also checks that the checker does not replace declarations where `auto` would infer an initializer-list type or the wrong iterator type.

## Risks
False positives can alter types when a non-const iterator initializes a const iterator, or when brace initialization changes `auto` deduction. Maintaining coverage across many container spellings is important because iterator traits can be hidden behind typedefs.

## Test/Build Signals
The `RUN` line is `%check_clang_tidy -std=c++11,c++14 %s modernize-use-auto %t -- -- -I %S/Inputs/use-auto`. Success requires all marked iterator declarations to be rewritten to `auto` and negative cases to stay unchanged.
