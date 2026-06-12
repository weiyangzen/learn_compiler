# Research: sources/gcc/libstdc++-v3/testsuite/22_locale/codecvt/codecvt_unicode.h

## Purpose
Shared conversion test harness for Unicode codecvt facets. It centralizes exhaustive ok/partial/error coverage for UTF-8, UTF-16, UTF-32, and UCS-2 paths so thin driver files can instantiate the same behavioral checks against different facet types.

## Important APIs/Data Structures
- Facet types: `codecvt<InternT, ExternT, mbstate_t>`, `codecvt<InternT, char, mbstate_t>`
- Key entry points: `utf8_to_utf32_in_ok()`, `utf8_to_utf32_in_partial()`, `utf8_to_utf32_in_error()`, `utf8_to_utf32_in()`, `utf32_to_utf8_out_ok()`, `utf32_to_utf8_out_partial()`
- Local data structures: `test_offsets_ok`, `test_offsets_partial`, `CharT`, `test_offsets_error`, `T`, `InternT`
- State carrier: `std::mbstate_t` is zero-initialized or default-initialized and passed through conversion calls
- Assertion surface: `VERIFY` from `testsuite_hooks.h` checks return codes, pointer advancement, and converted payloads

## Control Flow
- Template helpers split coverage into `ok`, `partial`, and `error` scenarios for both input and output conversions, then aggregate them into top-level `test_*_cvt` entry points.
- Each scenario iterates over precomputed size/offset tables, calls `in`, `out`, or `length`, and checks result codes together with `in_next`/`out_next` pointer positions.

## Dependencies
- Headers: `algorithm`, `locale`, `testsuite_hooks.h`

## Integration Points
- Included by the `codecvt_unicode_*` driver files, which choose concrete facet specializations and feed them into the shared helper surface.
- Its expectations encode the contract that libstdc++ `codecvt` specializations must satisfy for Unicode decoding, encoding, and error reporting.

## Risks
- Partial-conversion semantics are subtle: incorrect `in_next`/`out_next` advancement can break callers even when converted payloads look correct.
- BOM and endian-mode handling are easy to regress because the same byte sequence is interpreted differently under neighboring facet modes.

## Test/Build Signals
- DejaGNU mode is inherited from including or consuming tests rather than declared in this file directly.
- Assertion density: `361` `VERIFY` checks appear in the file, mostly validating result enums, next pointers, sizes, and produced code units.
- Representative checks: `VERIFY (char_traits<ExternT>::length (in) == 10);`; `VERIFY (char_traits<InternT>::length (exp) == 4);`; `VERIFY (t.in_size <= array_size (in));`
