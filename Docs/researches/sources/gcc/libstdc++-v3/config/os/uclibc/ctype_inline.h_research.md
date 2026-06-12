# Research: sources/gcc/libstdc++-v3/config/os/uclibc/ctype_inline.h

## Purpose
This header provides the uClibc-specific inline implementation of `std::ctype<char>` classification and scan methods. It exposes the fast path that operates directly on the facet's classification table.

## Important APIs / Data Structures
- `ctype<char>::is(mask, char) const`
- `ctype<char>::is(const char*, const char*, mask*) const`
- `ctype<char>::scan_is(mask, const char*, const char*) const`
- `ctype<char>::scan_not(mask, const char*, const char*) const`
- `_M_table` is the underlying classification table, typically `__C_ctype_b`.

## Control Flow
- All methods are simple loops or direct table lookups.
- Indexing consistently casts to `unsigned char`, which protects against signed-`char` underflow when classifying high-bit bytes.
- The scan methods inspect `_M_table` directly instead of routing back through another helper call.

## Dependencies
- Depends on the mask type from `uclibc/ctype_base.h`.
- Depends on `_M_table` being initialized by `uclibc/ctype_configure_char.cc`.
- Included internally by the locale implementation for this target.

## Integration Points
- Used by all libstdc++ callers that query the `std::ctype<char>` facet on uClibc systems.
- Complements the direct-table constructor logic in the companion `.cc` file.

## Risks
- Incorrect or stale classification tables immediately affect every inline use site.
- The API assumes valid pointer ranges and adequate output storage for the bulk `is` overload.
- Since this is inline code, defects multiply across all translation units that include the locale headers.

## Test / Build Signals
- Build-time signal is straightforward compilation against the uClibc facet declarations.
- Runtime signal comes from locale classification and tokenization tests, especially with non-ASCII bytes.
- The consistent unsigned indexing reduces one class of portability defect.
