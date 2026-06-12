# Research: sources/llvm-project/libcxx/test/std/utilities/function.objects/func.search/func.search.bmh/implicit_ctad.pass.cpp

## Purpose
Tests implicitly generated CTAD for `std::boyer_moore_horspool_searcher`.

## Important APIs/Data Structures
Important APIs are `std::boyer_moore_horspool_searcher`, `std::hash<char>`, `std::equal_to<>`, `std::not_equal_to<>`, and `ASSERT_SAME_TYPE`.

## Control Flow
`main` constructs searchers from `char const*` pattern iterators with default arguments, custom hash plus predicate, and custom hash alone. Each block asserts the deduced class template specialization.

## Dependencies
Direct includes are `<functional>`, `"test_macros.h"`, which keep the test focused on the named standard facility and the libc++ test support macros/helpers that appear in the source.

## Integration Points
This checks class template argument deduction for the C++17 Horspool searcher utility declared in `<functional>`.

## Risks
Wrong deduction guides or constructor signatures would produce incorrect hash/predicate template arguments or fail construction.

## Test/Build Signals
Lit/build annotations: `UNSUPPORTED: c++03, c++11, c++14`. Runtime `assert` checks and compile-time `static_assert`/`ASSERT_SAME_TYPE` checks are the primary pass signals.
