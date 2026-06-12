# Research: sources/llvm-project/libcxx/test/std/language.support/cmp/compare.syn/named_functions.pass.cpp

## Purpose
This file provides coverage for `<compare>` named predicate helpers. The single constexpr test calls `std::is_eq`, `is_neq`, `is_lt`, `is_lteq`, `is_gt`, and `is_gteq` across strong, weak, and partial ordering values.

## Important APIs/Data Structures
Important surfaced APIs and local structures include `std::strong_order`, `std::weak_order`, `std::partial_order`, `std::strong_ordering`, `std::weak_ordering`, `std::partial_ordering`, `std::is_eq`, `std::is_neq`, `std::is_lt`, `std::is_lteq`, `std::is_gt`, `std::is_gteq`, local `test`.
The declared include surface is `<compare>`, `<cassert>`, `"test_macros.h"`.

## Control Flow
The test is organized around `test`, `main`. `main` invokes the runtime/constexpr checks and returns zero after assertions pass.
Key checks are expressed through assertions or expected diagnostics such as `assert(!std::is_eq(std::strong_ordering::less));`; `assert( std::is_eq(std::strong_ordering::equal));`; `assert(!std::is_eq(std::strong_ordering::greater));`; `assert(!std::is_eq(std::weak_ordering::less));`.

## Dependencies
standard headers `<compare>`, `<cassert>`; local test support `"test_macros.h"`

## Integration Points
Integrates with libc++ C++20 comparison conformance coverage and catches regressions in `<compare>` category types, concepts, traits, and named comparison functions.

## Risks
Lit feature annotations narrow the configurations where the result is meaningful; changes to platform support may require revisiting those guards. Comparison-category tests encode subtle overload resolution and category-conversion rules; broad changes can silently alter overload participation.

## Test/Build Signals
compile-and-run pass test lit annotations: `// UNSUPPORTED: c++03, c++11, c++14, c++17` assertion/diagnostic signals: 67 checked lines, including `assert(!std::is_eq(std::strong_ordering::less));` and `assert( std::is_eq(std::strong_ordering::equal));`
