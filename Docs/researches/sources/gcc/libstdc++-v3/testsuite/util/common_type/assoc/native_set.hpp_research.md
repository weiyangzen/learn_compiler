# Research: sources/gcc/libstdc++-v3/testsuite/util/common_type/assoc/native_set.hpp

## Purpose
This adapter exposes `std::set` as a PBDS-test-compatible "native" container so the same harnesses can compare PBDS trees against a standard-library baseline.

## Important APIs/Data Structures
- Template `native_set<Key, Cmp_Fn, _Alloc>` derives from `std::set<Key, Cmp_Fn, rebind<Key>::other>`.
- Exposes `container_category = native_tree_tag` and `const_iterator`.
- Provides constructors from iterators and static metadata methods `name()` and `desc()`.

## Control Flow
- No dynamic logic beyond forwarding construction to the base container.
- Reporting code calls `name()`/`desc()` to identify the adapter as `"n_set"` / `"std_set"`.

## Dependencies
- Includes PBDS standard-policies support, `native_tree_tag`, `<io/xml.hpp>`, and `<string>`.

## Integration Points
- Used by `common_type/assoc/string_form.hpp` and PBDS performance/regression drivers as a standard-library comparison point.

## Risks
- It is a very thin wrapper, so any expected PBDS-like extension points beyond constructors and metadata are unavailable.
- Because it inherits directly from `std::set`, API changes in the wrapped type propagate immediately.

## Test/Build Signals
- No standalone tests.
- Successful compilation and use inside generic PBDS harnesses is the intended signal.
