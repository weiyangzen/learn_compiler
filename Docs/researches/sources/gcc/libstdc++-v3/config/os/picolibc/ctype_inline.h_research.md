# Research: sources/gcc/libstdc++-v3/config/os/picolibc/ctype_inline.h

## Purpose
This header provides the inline `std::ctype<char>` classification helpers for the picolibc target in libstdc++. It keeps the hot-path character tests in the header so locale classification can be inlined by callers while leaving non-inline virtual operations in the platform `ctype` implementation files.

## Important APIs / Data Structures
- `ctype<char>::is(mask, char) const` checks a single character by consulting `_M_table`.
- `ctype<char>::is(const char*, const char*, mask*) const` bulk-classifies a character range into a mask vector.
- `ctype<char>::scan_is` and `scan_not` search a range for the first character matching or not matching a mask.
- `_M_table` is the core lookup table supplied by the platform `ctype<char>` facet setup.
- `ctype_base::mask` is the bitmask type defined by the active target configuration.

## Control Flow
- Single-character classification casts to `unsigned char` before indexing, which avoids negative indexing when plain `char` is signed.
- Range classification walks from `__low` to `__high`, writes one mask per input byte, and returns the end pointer unchanged.
- The scan helpers advance one byte at a time and stop at the first success or the end of the range.

## Dependencies
- Depends on `std::ctype<char>` declarations from libstdc++ locale headers.
- Relies on `_M_table` being initialized by the target-specific `ctype<char>` constructor.
- Uses `ctype_base::mask`, which for picolibc comes from the generic locale machinery selected for the target.

## Integration Points
- Included internally by libstdc++ locale headers when building the picolibc configuration.
- Works with whichever `ctype_configure_char.cc` or generic `ctype<char>` constructor supplies `_M_table`.
- Feeds higher-level locale consumers such as streams, parsing, and formatted input that call `std::ctype<char>` facet methods.

## Risks
- Correctness depends entirely on `_M_table` contents; this file does not validate the table source.
- There is no locale switching logic here, so any mismatch between picolibc tables and the configured locale facet will propagate directly.
- Bulk operations assume valid `[__low, __high)` pointers and a sufficiently large output mask buffer.

## Test / Build Signals
- The file has no standalone tests or assertions; confidence comes from successful libstdc++ locale builds on picolibc targets.
- Build-time signal is mainly that the header compiles against the selected `ctype<char>` definition and target mask type.
- Runtime signal would come indirectly from locale and stream tests that exercise `ctype<char>` classification and scanning.
