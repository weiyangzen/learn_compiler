# Research: sources/gcc/libvtv/testsuite/libvtv.cc/derived-lib.cpp

## Purpose
This helper translation unit defines the library side of a cross-translation-unit destruction test. It provides a private derived implementation, a factory that returns it as `Base*`, and a destroy helper that performs virtual deletion through the base type.

## Important APIs/Data Structures
- Important symbols are `Derived_Private`, `GetPrivate()`, and `Destroy(Base*)`.
- The file relies on the external `Base` declaration from `lib.h`, which is not part of this research subset.

## Control Flow
`GetPrivate` allocates the hidden derived class and erases it to `Base*`. `Destroy` later deletes any `Base*` it receives, forcing the virtual destructor dispatch to be verified across a TU boundary.

## Dependencies
It depends on `lib.h`, `printf`, and the compiler-generated VTV hooks around the virtual destructor call.

## Integration Points
It is linked with `derived-main.cpp`; together they check that factories and deletion helpers compiled in different objects still share the correct vtable-map state.

## Risks
- Because `lib.h` is out of scope here, the exact base-class contract is inferred from use sites rather than read directly.

## Test/Build Signals
The file has no standalone driver. Its practical signal is successful compilation and linkage as a helper translation unit or header in the companion testcase.
