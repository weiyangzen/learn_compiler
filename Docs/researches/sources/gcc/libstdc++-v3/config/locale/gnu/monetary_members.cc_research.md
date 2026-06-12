# Research: sources/gcc/libstdc++-v3/config/locale/gnu/monetary_members.cc

## Purpose
Implements the GNU `std::moneypunct` backend for libstdc++ by caching monetary punctuation, signs, grouping, currency symbols, and positive/negative formatting patterns for `char` and `wchar_t`.

## Important APIs/Data Structures
- `money_base::_S_construct_pattern` reduces locale sign/currency-placement flags into a `money_base::pattern`.
- `moneypunct<char, true/false>::_M_initialize_moneypunct` and `moneypunct<wchar_t, true/false>::_M_initialize_moneypunct` populate `__moneypunct_cache`.
- `__moneypunct_cache` stores decimal point, thousands separator, grouping, signs, currency symbol, fractional digits, and format patterns.
- The file reuses `__narrow_multibyte_chars` from GNU numeric support for narrow multibyte separators.

## Control Flow
- The C-locale path installs hard-coded defaults such as `.`/`,` separators, empty signs, zero fractional digits, and the default pattern.
- The named-locale path queries `__nl_langinfo_l`, copies variable-length strings into owned buffers, and builds positive/negative patterns with `_S_construct_pattern`.
- If locale data exposes null decimal or thousands separators, the code falls back to C-locale-compatible placeholders instead of keeping null values in the cache.
- The wide-character path uses GNU `_NL_*_WC` entries and locale switching helpers to convert multibyte signs/symbols with `mbsrtowcs`.
- Destructors free only owned allocations and avoid deleting the synthetic `"()"` negative-sign fallback.

## Dependencies
- `<locale>` and `<bits/c++locale_internal.h>`.
- GNU locale APIs and constants such as `__nl_langinfo_l`, `__uselocale`, `__MON_DECIMAL_POINT`, `__INT_CURR_SYMBOL`, and `_NL_MONETARY_*_WC`.
- Multibyte conversion APIs including `mbsrtowcs` and `setlocale` on older-glibc fallback paths.

## Integration Points
- Supplies the cached data used by the libstdc++ monetary I/O facets.
- Shares narrow multibyte-separator normalization with `config/locale/gnu/numeric_members.cc`.
- Depends on the GNU locale backend rather than the simpler IEEE 1003.1-2001 stub locale path.

## Risks
- The implementation is GNU-libc-specific and relies on non-portable locale tokens.
- Exception safety is manual because buffers are individually allocated and installed.
- Multibyte separator/sign narrowing can lose fidelity for locales that cannot be transliterated to a single narrow character.
- Older-glibc fallback code temporarily mutates locale state, which is more fragile under concurrency.

## Test/Build Signals
- Build-time coverage requires GNU locale internals and, for wide-character code, `_GLIBCXX_USE_WCHAR_T`.
- High-value tests are locale-sensitive money formatting/parsing cases, especially sign-placement variants, empty separators, and wide-character locales with multibyte signs or currency symbols.
