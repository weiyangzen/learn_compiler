# Research: sources/llvm-project/libcxx/test/std/iterators/iterator.primitives/iterator.operations/advance.pass.cpp

## Purpose
This file is a libc++ iterator operation conformance test. It tests `std::advance` for input, bidirectional, random-access iterators, and pointers.
The local synopsis targets: `  All of these became constexpr in C++17`; `template <InputIterator Iter, class Distance>`; `  constexpr void advance(Iter& i, Distance n);`; `template <BidirectionalIterator Iter, class Distance>`.

## Important APIs/Data Structures
`std::advance`, iterator test wrappers, difference types, constexpr macros, and position assertions.
Notable API names present in the source include `std::size`, `std::advance`, `iterator_traits`, `std::iterator`.

## Control Flow
advances iterators forward and backward where allowed and verifies final base positions at runtime and C++17 constexpr time.
The test is driven from `main`, commonly through small templated helpers and repeated char/wchar_t instantiations when wide characters are available.

## Dependencies
Depends on standard headers: `<iterator>`, `<cassert>`, `<cstddef>`, `<type_traits>`; libc++ test helpers: `test_macros.h`, `test_iterators.h`.

## Integration Points
The file integrates with libc++ lit testing through its path-based standard-clause organization, `test_macros.h` feature gates, and helper headers under the libc++ test support tree. It exercises public standard-library APIs rather than project-local implementation headers.

## Risks
category dispatch and negative distances for non-bidirectional iterators are the key boundaries.

## Test/Build Signals
This is a `runtime pass test` source in the libc++ test suite. It contains 3 runtime `assert` calls, 0 `LIBCPP_ASSERT` checks, and 2 `static_assert` checks in the current file.
Expected outcome is successful compilation and execution under supported lit configurations.
