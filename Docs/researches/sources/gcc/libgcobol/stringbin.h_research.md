# Research: sources/gcc/libgcobol/stringbin.h

## Purpose
`stringbin.h` declares the exported numeric string/packed-decimal conversion entry points implemented in `stringbin.cc`.

## Important APIs/data structures
- `bool __gg__binary_to_string_ascii(char *result, int digits, __int128 value)`
- `bool __gg__binary_to_string_encoded(char *result, size_t digits, __int128 value, cbl_encoding_t encoding)`
- `void __gg__binary_to_packed(unsigned char *result, int digits, __int128 value)`
- `__int128 __gg__numeric_display_to_binary(unsigned char *sign_byte, const unsigned char *digits, int ndigits, cbl_encoding_t encoding)`
- `__int128 __gg__packed_to_binary(const unsigned char *psz, int nplaces)`
- All functions use `extern "C"` to preserve a stable runtime ABI.

## Control flow
This header is declarative only. Callers invoke these functions to move between `__int128`, display numeric bytes, and packed decimal bytes.

## Dependencies
- Relies on `size_t` and `cbl_encoding_t` being available through surrounding includes.
- Couples directly to the implementations in `stringbin.cc`.

## Integration points
- Consumed by runtime numeric handling and any frontend-generated helpers that need the conversions.
- Works alongside `valconv.h` and `libgcobol.h` in the conversion subsystem.

## Risks
- ABI mismatches in `__int128` usage or signedness expectations would be severe and subtle.
- The header itself does not describe ownership or termination guarantees; callers must know, for example, that string conversion routines may not append a NUL terminator.

## Test/build signals
- Link-time success indicates symbol availability.
- Behavioral tests should verify that callers respect buffer sizing, digit counts, and truncation-return conventions.
