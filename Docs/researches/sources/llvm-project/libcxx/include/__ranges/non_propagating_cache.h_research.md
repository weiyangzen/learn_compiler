# Research: sources/llvm-project/libcxx/include/__ranges/non_propagating_cache.h

## Purpose
Defines `ranges::__non_propagating_cache`, an optional-like cache whose value is intentionally not copied and is cleared on moves.

## Important APIs/Data Structures
`__non_propagating_cache<_Tp>` stores `optional<__wrapper>`, where `__wrapper` enables direct construction from forwarded arguments or from a function result. `__empty_cache` is a zero-state substitute used when no cache is required.

## Control Flow
Copy construction and copy assignment create/reset an empty cache. Move construction and move assignment reset the source, and move assignment also resets the destination. `__emplace` and `__emplace_from` materialize the cached object; dereference returns it.

## Dependencies
Uses `optional`, `addressof`, iterator traits headers, forwarding utilities, and requires `_Tp` to be an object type.

## Integration Points
Used by views such as `lazy_split_view`, `split_view`, and `reverse_view` to cache begin results without propagating iterators that may point into another view instance.

## Risks
Callers must check `__has_value()` before dereference. Reset-on-copy semantics are essential for correctness but can surprise maintainers expecting ordinary optional behavior. Cached iterators can be invalid if the owning view mutates.

## Test/Build Signals
Available in C++20 and later. Tests should verify no copy propagation, source reset after move, `__emplace_from` elision-friendly construction, and view begin-cache behavior.
