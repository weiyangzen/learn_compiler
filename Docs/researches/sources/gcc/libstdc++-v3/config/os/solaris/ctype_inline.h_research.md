# Research: sources/gcc/libstdc++-v3/config/os/solaris/ctype_inline.h

## Purpose
This header supplies the inline Solaris implementation of the `std::ctype<char>` classification and scanning methods. It gives callers a direct table-based fast path for common character queries.

## Important APIs / Data Structures
- `ctype<char>::is(mask, char) const` classifies one byte by reading `_M_table`.
- `ctype<char>::is(const char*, const char*, mask*) const` writes a parallel classification buffer.
- `scan_is` and `scan_not` search a byte sequence using direct table tests.
- `_M_table` contains Solaris `mask` entries, typically sourced from `__ctype_mask`.

## Control Flow
- All code paths are simple linear scans or single-table lookups.
- The implementation consistently casts bytes to `unsigned char` before indexing `_M_table`.
- `scan_is` and `scan_not` avoid the extra function call through `this->is` and inspect the table directly.

## Dependencies
- Depends on the Solaris `ctype_base::mask` type and on `_M_table` being populated by the companion `.cc` file.
- Included into the `std::ctype<char>` definition by libstdc++ locale headers.

## Integration Points
- Complements `solaris/ctype_configure_char.cc`, which selects the underlying classification and conversion tables.
- Used by every libstdc++ path that invokes `std::ctype<char>` classification or scanning on Solaris.

## Risks
- Any mismatch between `_M_table` contents and the Solaris mask constants from `ctype_base.h` will produce silent misclassification.
- Range APIs assume valid pointers and enough space in the destination mask vector.
- Because everything is inline and branch-light, logic bugs here would be widely replicated at call sites.

## Test / Build Signals
- Build-time signal is successful inclusion into locale headers with a compatible `ctype<char>` definition.
- Runtime signals come from tests covering `isspace`, tokenization, and other locale-sensitive operations.
- The use of unsigned indexing reduces one common portability risk compared with some other target variants.
