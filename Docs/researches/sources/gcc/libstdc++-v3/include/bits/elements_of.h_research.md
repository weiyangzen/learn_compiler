# Research: sources/gcc/libstdc++-v3/include/bits/elements_of.h

## Purpose
This header defines `std::ranges::elements_of`, a small tag-like wrapper used by generator support to indicate that a coroutine should yield the elements of a range rather than a single value object.

## Important APIs/Data Structures
- `template<range _Range, typename _Alloc = allocator<byte>> struct elements_of`.
- Data members:
  - `range`: the wrapped range object, stored with `[[no_unique_address]]`.
  - `allocator`: an optional allocator, defaulting to `allocator<byte>`, also stored with `[[no_unique_address]]`.
- Deduction guide:
  - `elements_of(_Range&&, _Alloc = _Alloc()) -> elements_of<_Range&&, _Alloc>`.

## Control Flow
1. The header is only active when both `__glibcxx_ranges` and `__glibcxx_generator` are enabled.
2. Client code constructs `elements_of` from a range and optional allocator.
3. The deduction guide preserves forwarding-reference range category so downstream generator machinery can observe the original value category.
4. No runtime algorithm lives here; this header mainly establishes the type contract consumed elsewhere in `<generator>`.

## Dependencies
- Includes `bits/c++config.h` and `bits/version.h` for feature gating.
- Includes `bits/ranges_base.h` for the `range` concept and `bits/memoryfwd.h` for allocator-related forward declarations.
- In hosted mode it additionally includes `bits/allocator.h` so the default `allocator<byte>` is available.

## Integration Points
- Intended for internal and public `<generator>` support under `namespace std::ranges`.
- Couples range-yielding coroutine behavior to allocator selection without embedding generator logic in this file.
- The default allocator choice indicates integration with coroutine frame or yielded-range storage management elsewhere in libstdc++.

## Risks
- The type is simple, but its deduction guide stores `_Range&&`; misuse by downstream code could create dangling-reference hazards if temporaries are not handled correctly.
- Feature gating is strict, so consumers must not assume the type exists outside the required ranges/generator configurations.
- Because the file is only a contract surface, semantic mistakes are more likely to show up in generator code that consumes it rather than here directly.

## Test/Build Signals
- Compile-time coverage is the main signal: successful construction, deduction, and concept satisfaction in generator/ranges tests.
- Integration tests for `std::generator` yielding nested ranges would confirm that `elements_of` is recognized and its allocator member is threaded through correctly.
