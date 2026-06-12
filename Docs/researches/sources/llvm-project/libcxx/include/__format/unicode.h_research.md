# Research: sources/llvm-project/libcxx/include/__format/unicode.h

## Purpose
This header provides libc++'s internal Unicode decoding and extended grapheme cluster machinery for formatting. It supports display-width estimation, truncation boundaries, and escaped output behavior.

## Important APIs/Data Structures
`__consume_result` reports a decoded code point or an error replacement. `__code_point_view<char>` decodes UTF-8; `__code_point_view<wchar_t>` decodes UTF-16 or UTF-32 depending on `sizeof(wchar_t)`. `__extended_grapheme_cluster_break` implements the UAX #29 state machine. `__extended_grapheme_cluster_view` consumes a cluster and returns the first code point plus the last code-unit iterator.

## Control Flow
UTF-8 decoding uses `countl_one` to determine sequence length, validates continuation bytes, rejects overlong forms, surrogate encodings, and values beyond the Unicode range, then advances the iterator. Wide decoding rejects malformed surrogate pairs for UTF-16 and non-scalar values for UTF-32. The grapheme state machine evaluates GB rules for CR/LF, controls, Hangul syllables, extending marks, spacing marks, prepend, Indic conjuncts, emoji ZWJ sequences, and regional indicators.

## Dependencies
It depends on assertion support, bit operations, iterator concepts, `extended_grapheme_cluster_table.h`, `indic_conjunct_break_table.h`, and `string_view`.

## Integration Points
`parser_std_format_spec.h` uses `__extended_grapheme_cluster_view` for column-width estimation. `write_escaped.h` uses `__code_point_view` to escape well-formed and ill-formed code units. The generated Unicode property tables provide the state machine's classifications.

## Risks
Unicode conformance is subtle and version-sensitive. Iterator advancement on malformed input must remain consistent with callers that need to escape ill-formed code units. `_LIBCPP_HAS_UNICODE` disabled mode intentionally degrades to one-code-unit ASCII-like behavior, which changes semantics.

## Test/Build Signals
Important signals are Unicode format tests for UTF-8, UTF-16, UTF-32, malformed sequences, grapheme clusters, emoji ZWJ sequences, regional flags, Indic conjuncts, and builds with wide characters or Unicode disabled.
