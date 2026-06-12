# Research: sources/gcc/libstdc++-v3/src/c++11/codecvt.cc

## Purpose
Implements libstdc++'s Unicode `codecvt` facets and helper conversions for UTF-8, UTF-16, UCS-2, and UCS-4 across `char`, `char8_t`, `char16_t`, `char32_t`, and `wchar_t`.

## Important APIs/data structures
- Internal helper type `range<Elem, Aligned>` abstracts pointer-range reads and writes, including an unaligned specialization for UTF-16 through `char*`.
- Core conversion helpers include `read_utf8_code_point`, `write_utf8_code_point`, `read_utf16_code_point`, `write_utf16_code_point`, `ucs2_in/out`, `ucs4_in/out`, `utf16_in/out`, and span calculators.
- Implements virtual members for `codecvt<...>`, `__codecvt_utf8_base<...>`, `__codecvt_utf16_base<...>`, and `__codecvt_utf8_utf16_base<...>`.
- BOM constants and `codecvt_mode` bit operations control header generation/consumption and endian handling.

## Control flow
- Low-level readers validate UTF-8 and UTF-16 sequences, distinguishing complete code points, partial sequences, and invalid input via sentinel values.
- Mid-level helpers convert whole ranges while updating `from.next`/`to.next` and returning `codecvt_base::ok`, `partial`, or `error`.
- Facet methods wrap those helpers, translate raw buffer pointers into `range` objects, and implement `do_in`, `do_out`, `do_unshift`, `do_length`, and `do_max_length`.
- `wchar_t` specializations branch on `__SIZEOF_WCHAR_T__`, and `char8_t` specializations are compiled only when `_GLIBCXX_USE_CHAR8_T` is enabled.

## Dependencies
- `<codecvt>`, `<cstring>`, and `<bits/stl_algobase.h>`.
- Relies on compile-time endianness macros and C++11/char8_t support.
- `src/c++11/Makefile.am` forces compilation with `-fchar8_t`.

## Integration points
- Core runtime implementation for Unicode locale facets exposed through standard `codecvt` machinery.
- Explicitly instantiated facet base classes and `codecvt_byname` specializations anchor ABI-visible symbols in the library.

## Risks
- Unicode edge cases are dense: surrogate validation, BOM handling, endianness, and partial-buffer behavior all need to remain consistent across many facet types.
- A large amount of logic is duplicated structurally across specializations, increasing regression risk when fixing one path.
- Because `codecvt` interfaces are stateful by design but these Unicode facets treat `mbstate_t` as unused, callers expecting shift-state semantics would be disappointed.

## Test/build signals
- `src/c++11/Makefile.am` gives this file a dedicated `-fchar8_t` compile rule, making it a known special case.
- Validation should include UTF-8/UTF-16 round trips, invalid-sequence handling, `do_length` truncation behavior, BOM modes, and host-endianness coverage.
