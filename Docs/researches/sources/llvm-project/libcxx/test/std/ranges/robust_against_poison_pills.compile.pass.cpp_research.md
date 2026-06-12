# Research: sources/llvm-project/libcxx/test/std/ranges/robust_against_poison_pills.compile.pass.cpp

## Purpose
This compile-only test verifies that ranges customization point objects and comparison CPOs are robust against namespace-scope "poison pill" overloads. It ensures only valid hidden friends or standard customization paths are considered.

## Important APIs/Data Structures
The tested APIs include `std::strong_order`, `std::weak_order`, `std::partial_order`, `std::compare_strong_order_fallback`, `std::compare_weak_order_fallback`, `std::compare_partial_order_fallback`, `std::ranges::iter_move`, `std::ranges::iter_swap`, and range access CPOs such as `begin`, `end`, `rbegin`, `rend`, and `size`. Local types model hidden-friend success and global-function poison-pill failure.

## Control Flow
The file declares global or namespace functions before including standard headers, then uses `std::is_invocable_v` static assertions to verify intended CPO invocability. There is no runtime path.

## Dependencies
It depends on `<compare>`, `<ranges>`, and `<type_traits>`. The placement of declarations before includes is part of the test setup.

## Integration Points
This guards CPO lookup behavior across ranges and comparison utilities. It protects generic code from accidental hijacking by unrelated global functions with matching names.

## Risks
Changing CPO implementation details can accidentally consider poison-pill overloads or reject hidden-friend customizations. Lookup order and ADL boundaries are the sensitive areas.

## Test/Build Signals
Compilation success is the signal. Failed invocability assertions indicate CPO lookup or constraint regressions.
