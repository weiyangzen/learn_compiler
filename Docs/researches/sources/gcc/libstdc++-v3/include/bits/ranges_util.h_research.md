# Research: sources/gcc/libstdc++-v3/include/bits/ranges_util.h

## Purpose
This header provides core internal range utilities used by `<ranges>`. Its main jobs are to define the CRTP `ranges::view_interface`, implement `ranges::subrange`, and expose a small set of foundational range algorithms (`find`, `find_if`, `find_if_not`, `mismatch`, `search`, `min`, `adjacent_find`) so `<ranges>` does not need to pull in the full algorithm header set.

## Important APIs and Data Structures
- `std::ranges::view_interface<_Derived>` supplies default view operations such as `empty`, `operator bool`, `data`, `size`, `front`, `back`, `operator[]`, and in newer modes `cbegin` and `cend`.
- `std::ranges::subrange<_It, _Sent, _Kind>` stores iterator/sentinel pairs, optionally caches a size, and models a borrowed range.
- `std::ranges::subrange_kind` distinguishes `sized` from `unsized` subranges.
- Internal concepts such as `__simple_view`, `__has_arrow`, `__convertible_to_non_slicing`, and `__pair_like_convertible_from` constrain conversions and tuple-like interop.
- Tuple protocol hooks (`get`, `tuple_size`, `tuple_element`) let `subrange` behave like a pair.
- Small algorithm function objects are exposed as inline customization-point-style objects such as `ranges::find` and `ranges::search`.

## Control Flow
- `view_interface` forwards almost every operation to the derived view via `_M_derived()`, with overload sets selected by concepts such as `forward_range`, `sized_range`, `contiguous_iterator`, and `random_access_range`.
- `subrange` constructor selection is driven by whether size must be stored explicitly (`_S_store_size`) or can be derived from iterator/sentinel arithmetic.
- `subrange::advance` handles negative motion for bidirectional iterators, updates cached size when present, and otherwise advances toward the sentinel with assertions against invalid positive/negative use.
- `ranges::find` has a fast path for contiguous, sized, identity-projected byte-like searches using `__builtin_memchr`; otherwise it falls back to a linear loop.
- `mismatch`, `search`, `min`, and `adjacent_find` are straightforward iterator loops with concept-constrained overloads for iterator/sentinel pairs and whole ranges.

## Dependencies
- Includes `bits/ranges_base.h`, `bits/utility.h`, `bits/invoke.h`, and `bits/cpp_type_traits.h`.
- Conditionally includes tuple/pair support from `bits/stl_pair.h` when tuple-like support is enabled.
- Relies on concepts, `ranges::begin/end/size`, `std::invoke`, iterator category concepts, and internal helpers such as `__make_unsigned_like_t`.

## Integration Points
- This header is an internal dependency of `<ranges>` and is guarded by both `__cplusplus > 201703L` and `__glibcxx_ranges`.
- `view_interface` is the common base for many library view types.
- `subrange` is used as the standard borrowed view wrapper and as the return type for range algorithms such as `search`.
- The tuple-like protocol and `enable_borrowed_range` specializations let other library components treat `subrange` as both a range and a structured binding target.

## Risks
- `view_interface` operations assume derived types satisfy the view/range contracts; misuse surfaces as concept failures or debug assertions rather than runtime recovery.
- `subrange` size caching must stay consistent with iterator movement; `advance` is the critical mutation path.
- The `memchr` optimization in `find` is only valid for tightly constrained type/projection combinations, so incorrect trait changes here would create silent behavioral bugs.
- Several behaviors are tied to defect report resolutions noted in comments, so compatibility-sensitive changes need careful standards review.

## Test and Build Signals
- Entire header is feature-gated for C++20-and-later ranges support.
- Comments reference library defect resolutions (`3433`, `3589`, `4112`), which are useful anchors for conformance tests.
- There is no paired `.tcc` file here; implementation is header-only and heavily constrained by concepts, so compile-time coverage matters as much as runtime tests.
