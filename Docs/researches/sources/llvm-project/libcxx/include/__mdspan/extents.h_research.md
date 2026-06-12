# Research: sources/llvm-project/libcxx/include/__mdspan/extents.h

## Purpose
Implements `std::extents`, `dextents`, and `dims`, which describe mdspan rank and static/dynamic extents.

## Important APIs/Data Structures
Defines helpers `__possibly_empty_array`, `__static_partial_sums`, `__maybe_static_array`, representability/index checks, class template `extents<_IndexType, _Extents...>`, aliases `dextents` and `dims`, deduction guides, and `__is_extents` traits.

## Control Flow
Static extents are encoded in the type and dynamic extents are stored compactly. Constructors accept dynamic values, arrays, spans, or other extents; they check representability, static/dynamic compatibility, and static extent matches. Observers return rank, dynamic rank, static extents, and runtime extents.

## Dependencies
Depends on assertions, arithmetic/same_as concepts, integer type traits, `array`, `span`, `limits`, forwarding utilities, and `unreachable`.

## Integration Points
All mdspan mappings and `mdspan` itself depend on `extents` for dimension metadata, index type, rank, and validation helpers.

## Risks
Integer conversion and representability checks are critical; mistakes can create negative or wrapped extents. The compact storage helpers must remain empty for fully static extents to preserve ABI/layout expectations.

## Test/Build Signals
Tests should cover all-static, all-dynamic, mixed extents, construction from packs/array/span/other extents, CTAD, equality, invalid static mismatches, and overflow/representability assertions.
