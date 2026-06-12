# Research: sources/llvm-project/libcxx/test/std/ranges/range.adaptors/range.all/all_t.compile.pass.cpp

## Purpose
This report covers `sources/llvm-project/libcxx/test/std/ranges/range.adaptors/range.all/all_t.compile.pass.cpp`, a libc++ conformance test in the `range.all` area. The file verifies the `views::all_t` alias selection rules for views, lvalue ranges, borrowed prvalues, and owning prvalues. In the broader adaptor family it exercises view normalization: preserving views, wrapping lvalue ranges by reference, and owning prvalue ranges. The source comments identify these specification targets: `===----------------------------------------------------------------------===//`; `template<viewable_range R>`; `using all_t = decltype(views::all(declval<R>()));`; `When T is a view, returns decay-copy(T)`.

## Important APIs/Data Structures
- Primary surface: `std::views::all`, `std::views::all_t`, `std::ranges::ref_view`, and `std::ranges::owning_view`.
- Named standard/tested APIs seen in the file: `std::ranges::enable_borrowed_range<BorrowableRange>`, `std::ranges::owning_view<BorrowableRange>`, `std::ranges::owning_view<Range>`, `std::ranges::ref_view<BorrowableRange>`, `std::ranges::ref_view<Range>`, `std::ranges::ref_view<const`, `std::ranges::view_base`, `std::views::all_t<BorrowableRange`, `std::views::all_t<BorrowableRange>`, `std::views::all_t<Range`, `std::views::all_t<Range>`, `std::views::all_t<T>`, `std::views::all_t<View`, `std::views::all_t<View>`, `std::views::all_t<const`, `views::all`.
- Local helper data structures/types: `BorrowableRange`, `Range`, `View`.

## Control Flow
- The test sets up small synthetic ranges/views and predicates tailored to the overload or constraint under examination.
- Compile-time checks use 18 static/type assertions to verify constraints, concepts, deduction, and exact return types.
- Runtime checks use 4 `assert` calls to validate observed iterator positions, values, sizes, moved-from state, or predicate behavior.
- There is no runtime driver; successful compilation is the signal, with invalid cases encoded as negated concepts or unavailable expressions.

## Dependencies
- Direct includes: `ranges`, `test_iterators.h`, `test_macros.h`.
- Local libc++ test-support dependencies: `test_iterators.h`, `test_macros.h`.
- It depends on the libc++ test harness interpretation of `*.pass.cpp` and `*.compile.pass.cpp` suffixes plus the `UNSUPPORTED` annotations.

## Integration Points
- Lives under the libc++ ranges adaptor tests and contributes coverage for `range.all` behavior.
- Integrates with neighboring tests through common helper headers and by checking the public standard-library interface rather than implementation internals.

## Risks
- These tests are sensitive to subtle standard wording details: overload participation, value category, borrowed-range propagation, and iterator category downgrades can regress without obvious runtime failures elsewhere.
- Const and non-const overloads are a risk area because simple-view/common-range differences change observable iterator and sentinel types.

## Test/Build Signals
- Header annotation excludes: `c++03, c++11, c++14, c++17`.
- Test mode: compile-only assertions.
- Assertion density: 18 compile-time/type checks and 4 runtime assertions.
- A passing build means the file compiles under supported language modes and, for `*.pass.cpp`, the produced executable exits normally.
