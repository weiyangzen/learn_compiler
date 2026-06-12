# Research: sources/gcc/libgcobol/valconv.cc

## Purpose
`valconv.cc` implements string editing and collation helpers used by COBOL value conversions, especially PICTURE-driven numeric-edited and alpha-edited formatting plus custom alphabet/currency handling.

## Important APIs/data structures
- Global state:
  - `std::unordered_map<size_t, alphabet_state> __gg__alphabet_states`
  - currency-sign state via `__gg__currency_signs` and `__gg__default_currency_sign` from other runtime headers
- Exported APIs:
  - `__gg__realloc_if_necessary`
  - `__gg__alphabet_create`
  - `__gg__string_to_numeric_edited`
  - `__gg__string_to_alpha_edited`
  - `__gg__currency_sign_init`
  - `__gg__currency_sign`
  - `__gg__remove_trailing_zeroes`
- Internal helpers:
  - `expand_picture`
  - `Lindex`
  - `Rindex`
- `alphabet_state` stores a 256-entry collation table plus low/high character bounds.

## Control flow
`__gg__realloc_if_necessary` rounds requested capacities up to the next power-of-two-like size before `realloc`. `__gg__alphabet_create` materializes a collation mapping for custom alphabets, preserving unspecified characters above the declared range so natural byte order still breaks ties. `__gg__string_to_numeric_edited` is the largest path: it expands the PICTURE, normalizes virtual decimal points, handles `CR/DB`, detects currency symbols, computes leftmost significant digits, and then walks source and destination right-to-left applying COBOL editing rules such as zero suppression, floating replacement, sign insertion, punctuation, and blanking. `__gg__string_to_alpha_edited` is simpler: it expands the PICTURE and substitutes blanks, literal zeroes/slashes, or source characters while respecting destination encoding. Currency helpers initialize or update sign mappings, and `__gg__remove_trailing_zeroes` trims formatted floating strings while preserving exponents.

## Dependencies
- Internal headers: `ec.h`, `common-defs.h`, `valconv.h`, `charmaps.h`, `exceptl.h`.
- Uses runtime globals such as `__gg__currency_signs`, `__gg__decimal_point`, and encoding/charmap helpers.
- Standard C/C++ utilities: `realloc`, `strlen`, `memmove`, `strtol`, `toupper`, `unordered_map`, `vector`.

## Integration points
- This is a central formatting backend for COBOL `PIC` editing behavior.
- Cooperates with charset support in `charmaps.h` and with numeric conversion routines that hand it raw digits or formatted float strings.
- The exported functions are declared in `valconv.h` and also referenced through higher-level runtime declarations in `libgcobol.h`.

## Risks
- Large parts of the logic encode COBOL editing semantics procedurally; correctness depends on many subtle branch conditions and is hard to audit locally.
- Several routines assume callers provided enough buffer space after picture expansion.
- Global alphabet and currency state make behavior process-wide and potentially non-thread-safe.
- `__gg__currency_sign_init` iterates by value (`for( auto str : __gg__currency_signs )`) rather than by reference, so it appears to clear copies instead of the underlying stored strings; that makes it a likely latent bug or no-op.

## Test/build signals
- Strong regression tests need broad coverage of `PIC` variants: `Z`, `*`, `B`, `0`, `/`, currency symbols, `V`, `CR/DB`, explicit signs, and zero values.
- Encoding-aware tests should confirm alpha-edited output under non-ASCII charmaps.
- The likely `__gg__currency_sign_init` issue is a candidate for targeted unit testing.
