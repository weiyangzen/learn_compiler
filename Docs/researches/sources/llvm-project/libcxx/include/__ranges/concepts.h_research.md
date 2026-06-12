# Research: sources/llvm-project/libcxx/include/__ranges/concepts.h

## Purpose
Defines the core C++20 ranges concepts and associated type aliases used throughout libc++ range implementations.

## Important APIs/Data Structures
Concepts include `range`, `input_range`, `borrowed_range`, `sized_range`, `view`, `output_range`, `forward_range`, `bidirectional_range`, `random_access_range`, `contiguous_range`, `common_range`, and `viewable_range`. Aliases include `sentinel_t`, `range_difference_t`, `range_value_t`, `range_reference_t`, `range_rvalue_reference_t`, `range_common_reference_t`, and `range_size_t`.

## Control Flow
All behavior is compile-time constraint evaluation. `viewable_range` rejects unsafe temporaries such as initializer lists unless they are valid movable non-view ranges or constructible views. C++23 helpers define concatenation concepts used by `join_with_view`.

## Dependencies
Depends on standard concepts, iterator traits and concepts, iter_move, range access/data/size, enable-borrowed-range, enable-view, type traits, and initializer lists.

## Integration Points
This is the central contract layer for all ranges headers in this work item. View adaptors use these concepts to select overloads, iterator categories, and borrowed behavior.

## Risks
Small concept changes have broad compile-time impact and can alter overload resolution throughout `<ranges>`. `contiguous_range` requires `ranges::data` to match `add_pointer_t<range_reference_t<T>>`, which is a strict conformance point. `viewable_range` is especially sensitive to lifetime safety.

## Test/Build Signals
Compile-only tests should assert concept truth tables across arrays, containers, views, move-only ranges, initializer lists, borrowed rvalues, non-common ranges, and contiguous ranges. C++23 tests should cover `__concatable` through `join_with_view`.
