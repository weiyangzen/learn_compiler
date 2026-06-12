# Research: sources/gcc/libstdc++-v3/testsuite/util/native_type/native_map.hpp

## Purpose
This adapter exposes `std::map` as a native baseline container for PBDS associative tests.

## Important APIs/Data Structures
- `native_map<Key, Data, Cmp_Fn, _Alloc>`.
- Inherits from `std::map<Key, Data, Cmp_Fn, rebind<pair<const Key, Data>>::other>`.
- Exposes `container_category = native_tree_tag`.
- Provides `name()` and `desc()` metadata.

## Control Flow
- Constructors simply forward to the base map.
- `name()` returns `"n_map"` and `desc()` emits XML `"std_map"`.

## Dependencies
- Includes `<map>`, `<string>`, PBDS utilities, `native_tree_tag`, and `<io/xml.hpp>`.

## Integration Points
- Used as a standard-library comparison point for PBDS tree map tests and benchmarks.

## Risks
- The wrapper adds almost no behavior, so any generic test expecting PBDS-specific extensions must treat it carefully.

## Test/Build Signals
- No standalone tests.
- Validated indirectly through generic harnesses that compare PBDS maps against `std::map`.
