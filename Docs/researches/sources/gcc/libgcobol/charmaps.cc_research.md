# Research: sources/gcc/libgcobol/charmaps.cc

## Purpose

`charmaps.cc` is the runtime implementation for `libgcobol` character encoding policy and conversion. It defines the global encoding state, the built-in translation tables for ASCII/CP1252/EBCDIC interactions, the registry of iconv-recognized encodings, and the conversion/cache entry points used by the compiler runtime.

## Important APIs/Data Structures

- Global runtime character state:
  `__gg__decimal_point`, `__gg__decimal_separator`, `__gg__quote_character`, `__gg__low_value_character`, `__gg__high_value_character`, `__gg__working_init`, `__gg__local_init`, `__gg__wsclear`, `__gg__currency_signs`, `__gg__default_currency_sign`, `__gg__ct_currency_signs`, `__gg__console_encoding`, `__gg__display_encoding`, and `__gg__national_encoding`.
- Hardcoded conversion/collation tables:
  `__gg__one_to_one_values`, `__gg__cp1140_to_cp1252_values`, `__gg__cp1252_to_cp1140_values`, `__gg__cp1252_to_ebcdic_collation`, and `__gg__ebcdic_to_cp1252_collation`.
- Encoding registry:
  the static `encodings[]` array of `encodings_t` entries maps many iconv names and aliases to `cbl_encoding_t` values and a `supported` bit.
- Public lookup/conversion entry points:
  `__gg__encoding_iconv_descr`, `__gg__encoding_iconv_name`, `__gg__encoding_iconv_valid`, `__gg__encoding_iconv_type`, `__gg__iconverter`, `__gg__miconverter`, and `__gg__get_charmap`.
- Runtime caches:
  `std::unordered_map<uint32_t, iconv_t> pairings` memoizes `iconv_open` handles by source/destination pair, and `map_of_encodings` memoizes `charmap_t` instances by `cbl_encoding_t`.

## Control Flow

- File initialization starts before `main` through the static `rt_encoding_t` object, which calls `setlocale(LC_CTYPE, "")`, inspects `nl_langinfo(CODESET)`, and derives `__gg__console_encoding`.
- Lookup helpers normalize encoding requests either by enum or by name, including slash-stripping and case-insensitive alias matching for string names.
- `__gg__iconverter` is the main conversion path:
  it prefetches the destination `charmap_t`, grows a static return buffer, fast-paths identical encodings, otherwise reuses or opens an `iconv_t`, then runs conversion.
- During conversion it applies COBOL-specific HIGH-VALUE repair logic for EBCDIC-like encodings, replacing `0xFF` with `0xDF` on input and reversing that fix on output when needed.
- If conversion errors occur and the caller did not request raw iconv error reporting, it inserts a replacement character appropriate for the destination width, optionally raises `ec_data_conversion_e` under `IN_TARGET_LIBS`, skips the offending byte, and continues.
- `__gg__miconverter` wraps the static-buffer converter with a heap copy for callers that need ownership.
- `__gg__get_charmap` lazily creates and caches `charmap_t` objects, forcing `custom_encoding_e` to `DEFAULT_SOURCE_ENCODING` when a concrete map is still required.

## Dependencies

- Depends on POSIX/iconv and locale APIs: `iconv.h`, `setlocale`, `nl_langinfo`, `CODESET`.
- Includes project headers `ec.h`, `common-defs.h`, `io.h`, `gcobolio.h`, `valconv.h`, `charmaps.h`, and `encodings.h`.
- Relies on `charmap_t` behavior declared in `charmaps.h`, especially `stride()`, `is_like_ebcdic()`, `is_like_utf8()`, `putch()`, and `mapped_character()`.
- Uses runtime exception machinery through `exception_raise(ec_data_conversion_e)` when building target libs.

## Integration Points

- This file is the concrete backend for the encoding abstractions exposed in `charmaps.h`.
- Runtime I/O, source decoding, figurative constant handling, currency symbol processing, and numeric/display conversions all depend on the globals and conversion functions here.
- Build integration is explicit in `Makefile.in`, where `charmaps.cc` is part of `libgcobol_la_SOURCES`.
- The behavior here also constrains compiler assumptions, because the file comment notes it is shared conceptually between `libgcobol` and `gcc/cobol`.

## Risks

- `__gg__iconverter` returns a static buffer, so nested or concurrent callers can clobber data; the file documents this, but it remains a practical hazard.
- The cached `iconv_t` handles are never closed, which is acceptable for process-lifetime caches but complicates leak accounting and long-running tool scenarios.
- HIGH-VALUE repair for EBCDIC is intentionally special-cased and documented as incomplete territory; edge cases in multi-encoding round trips are likely.
- The encoding registry is large and manually curated; alias mismatches or unsupported entries can produce silent fallback to `no_encoding_e`.
- Static initialization uses host locale state before normal runtime startup, which can create environment-sensitive behavior.

## Test/Build Signals

- Strong build signals are successful compilation against `iconv`, locale headers, and the exception/runtime headers.
- Practical verification points include correct console encoding detection, successful round-trip conversion between CP1252 and CP1140, and replacement behavior on invalid byte sequences.
- There is no direct unit-test harness in this file; most validation is implicit through runtime I/O behavior and downstream integration tests.
