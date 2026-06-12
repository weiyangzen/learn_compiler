# Research: sources/gcc/libstdc++-v3/testsuite/util/native_type/native_set.hpp

## Purpose
This adapter exposes `std::set` as a native baseline with PBDS-compatible metadata.

## Important APIs/Data Structures
- `native_set<Key, Cmp_Fn, _Alloc>`.
- Inherits from `std::set<Key, Cmp_Fn, rebind<Key>::other>`.
- Exposes `container_category = native_tree_tag`, `const_iterator`, and static `name()` / `desc()`.

## Control Flow
- Constructors just forward to the base set.
- Metadata identifies the wrapper as `"n_set"` and `"std_set"`.

## Dependencies
- Includes `<string>`, PBDS utilities, `native_tree_tag`, and `<io/xml.hpp>`.

## Integration Points
- Used as a native set baseline for PBDS associative tests and by string-format helpers.

## Risks
- Thin wrapper only; generic tests must not assume PBDS-specific extended methods.

## Test/Build Signals
- No direct tests.
- Successful instantiation in PBDS harnesses is the practical signal.
