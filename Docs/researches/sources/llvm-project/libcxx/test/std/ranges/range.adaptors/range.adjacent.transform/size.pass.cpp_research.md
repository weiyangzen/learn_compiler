# Research: sources/llvm-project/libcxx/test/std/ranges/range.adaptors/range.adjacent.transform/size.pass.cpp

## Purpose
Checks `adjacent_transform_view::size()` for sized ranges and correct `max(size - N + 1, 0)` style cardinality.

## Important APIs/Data Structures
`std::ranges::adjacent_transform_view`, `std::views::adjacent_transform`, transform callables from `helpers.h`, `std::regular_invocable` constraints, and result validators.

Local scaffolding observed in this file includes: test_sized_view, static_assert checks, test_nonconst_sized, test_strange_size, test_empty_range, test_N_greater_than_size, test. Header dependencies include <ranges>, <utility>, "test_macros.h", "helpers.h", "../range_adaptor_types.h".

## Control Flow
Builds fixture ranges or arrays, constructs the view either directly or through `views::adjacent_transform` pipe syntax, then validates the targeted member/adaptor behavior through assertions, type checks, and concepts. Arity is generally exercised for N=1 through N=5 plus short input cases where relevant. `main` runs constexpr-capable helper tests and repeats them in `static_assert` where present.

## Dependencies
Depends on `<ranges>`, tuple/array/assert/type-trait support, this directory's `helpers.h`, and shared libc++ range adaptor fixtures from `../range_adaptor_types.h` or `../../range_adaptor_types.h` where the test needs custom view categories.

## Integration Points
Part of the libc++ C++23 `adjacent_transform_view` test matrix. It integrates with shared range adaptor test fixtures and verifies behavior expected by pipelines using `views::adjacent_transform`.

## Risks
Important risks are off-by-one window counts, constraints for ranges shorter than N, const/simple-view overload selection, preservation of base view ownership, and category/sized/common propagation. This file specifically targets: Checks `adjacent_transform_view::size()` for sized ranges and correct `max(size - N + 1, 0)` style cardinality.

## Test/Build Signals
UNSUPPORTED: c++03, c++11, c++14, c++17, c++20 Normal `.pass.cpp` with runtime `assert`s and often constexpr `static_assert` execution.
