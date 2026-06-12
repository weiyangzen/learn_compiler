# Research: sources/llvm-project/libcxx/include/__ranges/movable_box.h

## Purpose
Provides `ranges::__movable_box`, a storage wrapper used by views to hold callable or value objects that may be move-constructible without being normally assignable.

## Important APIs/Data Structures
`__movable_box_object` selects copy-constructible objects before C++23 and move-constructible objects in C++23. The primary `__movable_box<_Tp>` uses `optional<_Tp>` to allow an empty state. Optimized specializations store a `__movable_box_holder<_Tp>` directly when assignment can be implemented without an empty state.

## Control Flow
Construction forwards into the contained object. Primary-template copy/move assignment emplaces from the source or resets if the source is empty. Optimized assignment either defaults to `_Tp` assignment or destroy/reconstructs when nothrow construction makes an empty fallback unnecessary.

## Dependencies
Uses concepts for copy/move/default construction, `optional`, `construct_at`, `destroy_at`, `in_place_t`, type traits for noexcept and object-ness, and `_LIBCPP_NO_UNIQUE_ADDRESS`.

## Integration Points
Used by `single_view`, `repeat_view`, `transform_view`, `take_while_view`, and `zip_transform_view` to store values and predicates while preserving standard view assignment semantics.

## Risks
ABI and lifetime details are subtle. The no-unique-address optimization is disabled for some non-assignable types to avoid potentially overlapping subobject lifetime problems. C++20 and C++23 modes intentionally differ, so tests must cover both standard modes.

## Test/Build Signals
Compiled for C++20 and later. Signals include assignability matrices for copyable, movable-only, throwing construction, nothrow construction, empty-state behavior, `[[no_unique_address]]` layout expectations, and use inside view adaptors.
