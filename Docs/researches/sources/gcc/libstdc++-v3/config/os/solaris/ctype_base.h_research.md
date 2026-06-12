# Research: sources/gcc/libstdc++-v3/config/os/solaris/ctype_base.h

## Purpose
This header defines Solaris-specific `std::ctype_base` mask constants so libstdc++ can interpret Solaris `ctype.h` classification tables correctly. It forms the ABI-level agreement between `std::ctype<char>` and Solaris libc bit encodings.

## Important APIs / Data Structures
- `struct ctype_base` provides the `mask` constants used throughout locale classification.
- `typedef unsigned int mask` selects Solaris's expected table element width.
- `typedef int* __to_type` matches the Solaris upper/lower conversion table pointer representation.
- Classification constants bind to Solaris macros such as `_ISUPPER`, `_ISLOWER`, `_ISALPHA`, `_ISDIGIT`, `_ISPUNCT`, and `_ISBLANK`.

## Control Flow
- The file is declarative only.
- Derived masks such as `graph` and `alnum` are built as bitwise combinations of Solaris C library flags.
- `blank` is conditionally exposed for C++11 and later.

## Dependencies
- Depends on Solaris `ctype.h` defining the `_IS*` macro set with the semantics assumed here.
- Depends on libstdc++ facet code using the exact `mask` width this header declares.

## Integration Points
- Consumed by Solaris `ctype_inline.h` and `ctype_configure_char.cc`.
- Used transitively by all libstdc++ locale and iostream code paths that classify characters.

## Risks
- The comment explicitly notes that the mapping was validated against specific Solaris releases, so header drift in newer or different Solaris variants is a compatibility risk.
- `mask` width and table pointer types are ABI-sensitive; mismatches would corrupt classification results.
- Composite masks assume Solaris libc continues to define compatible relationships between the primitive `_IS*` bits.

## Test / Build Signals
- Successful compilation against Solaris headers is the first signal that the expected `_IS*` macros exist.
- Runtime locale tests and stream parsing tests provide the practical signal that the mappings still behave correctly.
- There are no compile-time assertions validating the macro values.
