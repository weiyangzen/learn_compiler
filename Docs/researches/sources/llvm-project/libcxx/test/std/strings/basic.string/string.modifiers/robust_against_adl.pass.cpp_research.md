# Research: sources/llvm-project/libcxx/test/std/strings/basic.string/string.modifiers/robust_against_adl.pass.cpp

## Purpose
This regression test verifies that `basic_string` range-based modifier overloads are robust against argument-dependent lookup when the input value type is char-like but carries an incomplete associated type.

## Important APIs/Data Structures
It defines `Holder<Incomplete>` and `Charlike<T>` with an implicit conversion to `char`, then exercises `append`, `assign`, `insert`, and `replace` on `std::string`.

## Control Flow
The test builds an array of `Charlike<Holder<Incomplete>>`, applies each modifier using iterator pairs, and checks the final string value. The same logic is run in constexpr mode for C++20 and later.

## Dependencies
The file depends on `<cassert>`, `<string>`, `"test_macros.h"`. These provide `std::basic_string`, assertions, allocator/iterator fixtures, feature-test macros, and any operation-specific helpers used directly by this test.

## Integration Points
This file is part of the string modifier suite, validating mutation APIs that share storage growth, iterator invalidation, allocator, exception-safety, and ASan annotation responsibilities in libc++.

## Risks
Unqualified internal calls that trigger ADL could require completing `Incomplete` or choose unrelated overloads. The test is narrow but important for template hygiene in modifier implementations.

## Test/Build Signals
Build/test signals include C++20 constexpr helper coverage, compile-time `static_assert` checks. Runtime success is indicated by all `assert` checks passing under the libc++ test runner. Compile-time success is indicated by the type traits or constexpr `static_assert` expressions remaining valid in the gated language modes.
