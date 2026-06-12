# Research: sources/llvm-project/libcxx/test/std/utilities/function.objects/comparisons/compare_three_way_functional.pass.cpp

## Purpose
Verifies that `std::compare_three_way` is available from `<functional>` without directly including `<compare>`.

## Important APIs/Data Structures
The only standard API under test is `std::compare_three_way` as declared through `<functional>`.

## Control Flow
`main` constructs the function object and compares integer pairs for less-than, equality, and greater-than outcomes using runtime assertions.

## Dependencies
Direct includes are `<functional>`, `<cassert>`, which keep the test focused on the named standard facility and the libc++ test support macros/helpers that appear in the source.

## Integration Points
This checks header integration: users including `<functional>` should get the C++20 comparison function object declaration.

## Risks
A header dependency regression could leave `std::compare_three_way` available only through `<compare>`, breaking code that follows the `<functional>` synopsis.

## Test/Build Signals
Lit/build annotations: `UNSUPPORTED: c++03, c++11, c++14, c++17`. Runtime `assert` checks and compile-time `static_assert`/`ASSERT_SAME_TYPE` checks are the primary pass signals.
