# Research: sources/llvm-project/libcxx/test/std/ranges/range.access/data.pass.cpp

## Purpose
- This file is a libc++ C++20 ranges access customization point test for `std::ranges::data/std::ranges::cdata`, focused on std::ranges::data and cdata CPO behavior. It is C++20-only, matching the availability of ranges CPOs or concepts under test.

## Important APIs/Data Structures
- Primary API under test: `std::ranges::data/std::ranges::cdata`.
- Important standard-library names used directly include `std::ranges::data`, `std::ranges::cdata`, `std::is_invocable_v`, `std::declval`, `std::ranges::contiguous_range`, `std::ranges::enable_borrowed_range`, `std::move`.
- The test creates local aliases such as `using RangeDataT = decltype(std::ranges::data);`; `using RangeCDataT = decltype(std::ranges::cdata);`; `using ContiguousIter = contiguous_iterator<const int*>;` to keep template-heavy checks readable.
- Local helper types/data structures include `Incomplete`, `DataMember`, `D`, `NC`, `VoidDataMember`, `Empty`, `EmptyDataMember`, `PtrConvertibleDataMember`, used to model accepted and rejected API shapes.
- Header surface exercised by this file includes `<ranges>`, `<cassert>`, `<type_traits>`, `"test_macros.h"`, `"test_iterators.h"`.

## Control Flow
- Execution is organized around `testReturnTypes`, `testDataMember`, `testViaRangesBegin`, `main`, with `main` invoking the concrete cases when this is a run test.
- The test combines `static_assert` invocability checks with constexpr/runtime calls on arrays, member functions, ADL customization functions, borrowed ranges, and invalid iterator-like return types.
- Observable checks in this file include 13 runtime `assert` checks, 98 compile-time assertion checks.

## Dependencies
- Direct includes are `<ranges>`, `<cassert>`, `<type_traits>`, `"test_macros.h"`, `"test_iterators.h"`.
- The file depends on libc++ test macros/configuration gates `ASSERT_SAME_TYPE`.
- Behavioral dependencies include libc++ iterator test utilities.

## Integration Points
- Integrates `<ranges>` CPO dispatch rules with array handling, member lookup, ADL lookup, borrowed-range filtering, iterator concepts, and header availability.
- Standard-version annotations ensure the file only participates when the language mode exposes the tested API surface.

## Risks
- Ranges CPO tests are sensitive to lookup-order changes, borrowed-range rules, incomplete-type SFINAE, and iterator concept conformance details.

## Test/Build Signals
- Lit classification: `compile-and-run pass test` based on the filename suffix.
- Lit/configuration directives present: `UNSUPPORTED: c++03, c++11, c++14, c++17`.
- Primary pass signal is successful compilation plus 13 runtime assertions and 98 compile-time assertions.
