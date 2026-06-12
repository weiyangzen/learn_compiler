# Research: sources/gcc/libstdc++-v3/src/c++26/text_encoding.cc

## Purpose
This file implements the locale-backed portions of C++26 `<text_encoding>` for libstdc++. It determines environment and locale encodings using the platform locale API and exposes that information through `std::text_encoding` and `std::locale`.

## Important APIs/Data Structures
- Internal helper `__locale_encoding(const char* name)` creates a `locale_t`, queries `CODESET` with `nl_langinfo_l`, and constructs a `text_encoding` from the resulting name.
- `std::text_encoding::environment()` returns the process environment encoding.
- `std::text_encoding::_M_is_environment() const` checks whether any alias of the current `text_encoding` matches the environment locale codeset.
- `std::locale::encoding() const` maps named locales, including special handling for `"C"` and `"*"`.

## Control Flow
- Each entry point builds a `locale_t` with `newlocale`, asks `nl_langinfo_l(CODESET, ...)` for the codeset, then frees the locale with `freelocale`.
- `locale::encoding()` special-cases single-character locale names before falling back to the generic helper.
- `_M_is_environment()` iterates over `aliases()` and uses `__unicode::__charset_alias_match` to compare them against the environment codeset.

## Dependencies
- Includes `<text_encoding>`, `<locale>`, and, when available, `<locale.h>`, `<xlocale.h>`, and `<langinfo.h>`.
- Entire implementation is guarded by `_GLIBCXX_USE_NL_LANGINFO_L` and `__CHAR_BIT__ == 8`.

## Integration Points
- Supplies the runtime pieces behind the `<text_encoding>` public API and the new `std::locale::encoding()` member.
- Depends on libstdc++’s internal charset alias machinery exposed through `text_encoding`.

## Risks
- Behavior is unavailable on platforms without `nl_langinfo_l`, so feature portability is limited.
- Encoding recognition is only as good as the locale’s codeset string and libstdc++’s alias matcher.
- The `"*"` locale-name case returns an empty encoding, which callers must treat as an unknown/unspecified result rather than a failure.

## Test/Build Signals
- The strong compile-time gating suggests tests need both positive and negative platform configurations.
- `__CHAR_BIT__ == 8` is an explicit contract: the implementation intentionally opts out on non-8-bit-byte targets.
