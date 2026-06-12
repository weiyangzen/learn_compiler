# Research: sources/gcc/libstdc++-v3/include/bits/unicode.h

## Purpose
`unicode.h` is an internal C++20 libstdc++ support header for Unicode-aware text handling. It provides transcoding iterators and views for UTF-8/16/32, grapheme-cluster segmentation utilities, display-width and truncation helpers, and compile-time/runtime charset checks used by higher-level formatting and text facilities.

## Important APIs/data structures
- `std::__unicode::__is_scalar_value(char32_t)` validates Unicode scalar values by rejecting surrogate code points and values above `0x10FFFF`.
- `std::__unicode::__is_single_code_unit<_CharT>(char32_t)` decides whether a code point fits in a single code unit of the destination encoding.
- `_Repl` is the default error handler and returns `U+FFFD` for malformed input.
- `_Null_sentinel_t` compares an input iterator against a null-terminated sequence by checking for a default-initialized code unit.
- `_Utf_iterator<_FromFmt, _ToFmt, _Iter, _Sent, _ErrorHandler>` is the core transcoding iterator. It decodes one code point from the source range, stores the encoded destination code units in `_M_buf`, and yields them one by one.
- `_Utf_view<_ToFormat, _View>` wraps a range and exposes it through `_Utf_iterator`, with aliases `_Utf8_view`, `_Utf16_view`, and `_Utf32_view`.
- Unicode property helpers such as `__field_width`, `__grapheme_cluster_break_property`, `__incb_property`, `__is_incb_linker`, and `__is_extended_pictographic` query generated tables from `unicode-data.h`.
- `_Grapheme_cluster_iterator_base` stores segmentation state such as current code point property, emoji ZWJ-sequence state, regional-indicator count, and Indic linker state.
- `_Grapheme_cluster_view<_View>` iterates extended grapheme clusters over a forward range converted to UTF-32 code points.
- `__field_width(basic_string_view<_CharT>)` computes display width by summing cluster widths, and `__truncate` shortens a string view to a maximum display width without splitting a grapheme cluster.
- `__literal_encoding_is_unicode`, `__literal_encoding_is_utf8`, `__literal_encoding_is_extended_ascii`, and `__charset_alias_match` support encoding detection and alias comparison.

## Control flow
- `_Utf_iterator` performs eager decode-on-positioning. Constructors call `_M_read()` when not at end, so dereference reads from `_M_buf` instead of re-decoding.
- `operator++` first advances within `_M_buf`; when the current code point’s buffered units are exhausted it advances the underlying iterator by `_M_to_increment` and decodes the next code point.
- Bidirectional `operator--` either moves backward within `_M_buf` or calls `_M_read_reverse()` to decode the previous code point from the underlying range.
- `_M_read()` dispatches to `_M_read_utf8`, `_M_read_utf16`, or `_M_read_utf32` based on source code-unit width. Reverse traversal similarly dispatches to `_M_read_reverse_utf8/16/32`.
- UTF-8/UTF-16 readers validate sequence structure, reject overlong or surrogate-based encodings, and call `_S_error()` for malformed input. `_S_error()` invokes the error handler and asserts the replacement is still a scalar value.
- `_M_update` re-encodes the decoded code point into destination code units and writes them into the internal fixed-size buffer.
- `_Grapheme_cluster_view::_Iterator::operator++` scans forward over UTF-32 code points and applies `_M_is_break`, which implements Unicode Annex #29 extended grapheme cluster rules including Hangul rules, Extend/ZWJ/SpacingMark handling, Indic linker rule GB9c, emoji ZWJ rule GB11, and regional-indicator pairing rules GB12/GB13.
- String-level width and truncation helpers build a `_Grapheme_cluster_view`, iterate cluster boundaries, and accumulate per-cluster widths.

## Dependencies
- Standard headers: `<array>`, `<bit>`, `<charconv>`, `<string_view>`, `<cstdint>`.
- Internal libstdc++ headers: `bits/stl_algo.h`, `bits/stl_iterator.h`, `bits/ranges_base.h`, `bits/ranges_util.h`.
- Generated include `unicode-data.h`, selected through `_GLIBCXX_GET_UNICODE_DATA 160000`, supplies width and segmentation property tables.
- Requires `__cplusplus >= 202002L`; many facilities depend on ranges concepts, iterator concepts, `std::bit_width`, and C++20 constexpr behavior.

## Integration points
- The file comment marks it as an internal header included by public headers such as `<format>`, not a direct public API surface.
- `_Utf_view` and `_Grapheme_cluster_view` opt into `ranges::enable_borrowed_range`, allowing higher-level range pipelines to preserve borrowing semantics from the wrapped range.
- Grapheme width/truncation helpers are shaped to support formatting/alignment logic where visible field width matters more than code-unit count.
- Literal encoding probes allow other library code to branch based on execution and wide-literal encodings when deciding whether text can be treated as Unicode.

## Risks
- `unicode.h` is unusually broad for a “bits” header: transcoding, grapheme segmentation, width computation, truncation, and charset probing all live together. Any change can affect multiple unrelated text paths.
- `_Utf_iterator` intentionally substitutes invalid input with a replacement scalar. That keeps outputs valid but can hide malformed source data if callers assume strict rejection.
- Reverse UTF-8 decoding is subtle and implements maximal-subpart handling for malformed continuation-byte runs. This logic is easy to regress with off-by-one changes.
- Grapheme-cluster behavior is coupled to the generated Unicode tables and to the embedded rule set documented as Unicode 15.1.0 / TR29 revision 43. If data and rule logic drift out of sync, segmentation can silently become nonconformant.
- Field width is approximated from Unicode width tables and grapheme heads. Terminal rendering differences or locale-specific expectations can still diverge from this model.

## Test/build signals
- The header is compiled only for C++20 and later, which is a strong build gate.
- It contains internal assertions such as validating replacement scalars in `_S_error()`, which provide debug-build checks.
- Embedded comments document external normative references: P2728R6 for transcoding iterator structure, Unicode FAQ UTF-16 notes for surrogate encoding, TR29 for grapheme boundaries, and TR22 alias matching for charset-name comparison.
- No standalone tests are defined here; confidence depends on downstream libstdc++ tests that exercise formatting, Unicode width/truncation, and transcoding behavior through public headers.
