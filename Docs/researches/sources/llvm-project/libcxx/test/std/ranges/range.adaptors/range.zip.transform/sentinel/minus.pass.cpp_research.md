# Research: sources/llvm-project/libcxx/test/std/ranges/range.adaptors/range.zip.transform/sentinel/minus.pass.cpp

## Purpose
This file covers zip_transform_view sentinel `minus` behavior for libc++'s `zip_transform_view` implementation, whose broader role is zipping several ranges and applying a callable to each tuple of current elements. This test isolates the nested sentinel contract rather than the whole adaptor pipeline.

## Important APIs/Data Structures
Primary standard surface: `zip_transform_view` and `std::views::zip_transform`. Referenced APIs and helper data structures include `sentinel_t`, `iterator_t`, `zip_transform_view`, `common_range`, `next`, `single_view`, `empty_view`, `views::iota`, `HasMinus`, `SentinelHasMinus`, `Iter`, `ConstIter`, `Sentinel`, `ConstSentinel`. Local declarations in the file include structs/classes none, concepts `HasMinus`, `SentinelHasMinus`, aliases `Iter`, `ConstIter`, `Sentinel`, `ConstSentinel`, and functions `test`, `main`.

## Control Flow
a `constexpr bool test()` builds representative buffers/views, exercises the adaptor, and is checked both at runtime and with `static_assert(test())`; `main` runs focused assertion blocks and returns zero on success.

## Dependencies
Standard headers: `<cassert>`, `<concepts>`, `<functional>`, `<ranges>`, `<tuple>`, `<utility>`. Local libc++ test support: `"../types.h"`, `"../../range_adaptor_types.h"`.

## Integration Points
Exercises the nested type surface of `zip_transform_view` that algorithms see after constructing the view through the public standard API.

## Risks
Sentinel regressions usually appear around mixed const/non-const comparison, distance calculation, and stopping exactly at either the base end or adaptor-imposed boundary.

## Test/Build Signals
Lit/build signals: UNSUPPORTED: c++03, c++11, c++14, c++17, c++20. The source has 204 lines and 53 total assertion/check macro sites, including 29 `static_assert` sites and 24 runtime/assertion-macro sites. It is a runtime `pass.cpp` test whose assertions execute under libc++ lit.
