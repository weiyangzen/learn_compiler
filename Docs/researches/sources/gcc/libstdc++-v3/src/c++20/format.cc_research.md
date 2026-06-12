# Research: sources/gcc/libstdc++-v3/src/c++20/format.cc

## Purpose
Implements locale-encoding support helpers used by chrono formatting in `<format>`, specifically conversion of locale-dependent byte strings into UTF-8 as required by the standard formatting machinery.

## Important APIs/Data Structures
- Non-standard locale facet `__encoding`, caching a `text_encoding` value and optional `iconv_t`.
- `__get_encoding_facet(const locale&)`
- `locale __with_encoding_conversion(const locale&)`
- `string_view __locale_encoding_to_utf8(const locale&, string_view, void*)`
- Internal conversion method `__encoding::conv(...)`

## Control Flow
When locale encoding support and 8-bit chars are available, the file can augment a locale with an `__encoding` facet. Conversion requests either return the input unchanged for UTF-8/ASCII/unknown locales or use `iconv` under a mutex to rewrite data into a caller-provided `std::string` buffer. Fallback stubs return the original locale and string unchanged when the feature macros are absent.

## Dependencies
- Defines `_GLIBCXX_USE_CXX11_ABI 1`.
- Includes `../c++26/text_encoding.cc` directly, plus `<format>`, `<chrono>`, `<memory>`, `<mutex>`, and optional `<iconv.h>`.
- Gated primarily by `_GLIBCXX_USE_NL_LANGINFO_L`, `__CHAR_BIT__ == 8`, and `_GLIBCXX_HAVE_ICONV`.

## Integration Points
The file lives in `std::__format` and supports chrono localization behavior clarified by P2419R2. It is tightly coupled to locale internals and `<format>` implementation details, which explains the special compile rule using `-fno-access-control`.

## Risks
- The direct inclusion of `text_encoding.cc` is unusual and increases coupling across language-version directories.
- Locale internals are manipulated directly, including manual copying of `_M_names[0]`, with an in-file FIXME referencing a libstdc++ bug.
- `iconv` stateful conversion and buffer growth loops are concurrency- and correctness-sensitive.

## Test/Build Signals
- The Makefiles compile this file with `-std=gnu++26 -fno-access-control`.
- Behavior changes materially with `_GLIBCXX_USE_NL_LANGINFO_L` and `_GLIBCXX_HAVE_ICONV`; without them the file degenerates to passthrough stubs.
