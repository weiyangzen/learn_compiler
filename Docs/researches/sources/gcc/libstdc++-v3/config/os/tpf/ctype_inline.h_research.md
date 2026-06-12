# Research: sources/gcc/libstdc++-v3/config/os/tpf/ctype_inline.h

## Purpose
This header contains the inline TPF implementation of `std::ctype<char>` classification and scan operations. It is the hot path that consumes the tables prepared by the TPF facet constructor.

## Important APIs / Data Structures
- `ctype<char>::is(mask, char) const`
- `ctype<char>::is(const char*, const char*, mask*) const`
- `ctype<char>::scan_is(mask, const char*, const char*) const`
- `ctype<char>::scan_not(mask, const char*, const char*) const`
- `_M_table` is the lookup table populated from TPF libc locale data.

## Control Flow
- Every path is table-driven.
- Single-byte and range-based classification cast to `unsigned char` before indexing, which is important for non-ASCII bytes on targets where `char` is signed.
- The scan functions perform linear search until the classification condition changes or the range ends.

## Dependencies
- Depends on TPF `ctype_base::mask` and the `_M_table` prepared by `tpf/ctype_configure_char.cc`.
- Included by the internal locale headers after the `std::ctype<char>` class definition is available.

## Integration Points
- Works directly with the constructor logic that selects classic C locale tables from TPF libc.
- Used pervasively by iostream extraction, locale-sensitive parsing, and other code that queries `std::ctype<char>`.

## Risks
- Misinitialized tables will propagate to all inline classification sites immediately.
- The API assumes valid pointer ranges and enough space in the output mask vector.
- Inline expansion makes behavior efficient but also spreads any defect widely across compiled call sites.

## Test / Build Signals
- Build-time signal is successful compilation with the TPF facet layout and mask type.
- Runtime signal comes from locale classification tests, especially with extended byte values and non-default locales.
- This file itself contains no checks; failures surface as incorrect classification behavior higher up.
