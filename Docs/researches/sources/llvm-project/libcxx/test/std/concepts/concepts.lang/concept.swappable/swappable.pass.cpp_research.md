# Research: sources/llvm-project/libcxx/test/std/concepts/concepts.lang/concept.swappable/swappable.pass.cpp

## Purpose
This test validates `std::swappable<T>` and `std::ranges::swap` behavior for ADL swap, arrays, references, pointers, unions, standard library containers, noexcept propagation, and negative nonmovable/nonassignable cases.

## Important APIs/Data Structures
The main APIs are `std::swappable` and `std::ranges::swap`. The `expected<T>` helper stores pre-swap values. `check_swap_21`, `check_swap_22`, and `check_swap_23` correspond to standard swap wording paths for direct swap, arrays, and move-based fallback. ADL fixture types come from `"type_classification/swappable.h"` and move-failure fixtures from `"type_classification/moveconstructible.h"`.

## Control Flow
Several `constexpr` functions perform swaps and use `assert` to verify values, then are themselves `static_assert`ed. `main` runs additional runtime/constexpr-compatible swaps for containers and optionals while checking noexcept expectations.

## Dependencies
The file includes `<concepts>`, `<algorithm>`, `<cassert>`, several containers, `<memory>`, `<optional>`, `<string>`, and libc++ test helper headers.

## Integration Points
It tests the public ranges swap customization point object, ADL lookup, container swap overloads, and the `swappable` concept that other object concepts depend on.

## Risks
ADL and noexcept propagation are the main hazards. Array element-wise swap and fallback move construction/assignment must not bypass custom swaps or over-accept const/nonmovable types.

## Test/Build Signals
The test compiles and runs. Compile failures indicate concept mismatch; runtime assertion failures indicate an actual swap path produced wrong values.
