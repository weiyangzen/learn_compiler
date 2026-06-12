# Research: sources/gcc/libgrust/rustc-lib/core/tests/char.rs

## Purpose
This file validates `char` conversion, parsing, Unicode-aware classification, case mapping, escaping, UTF encoding, UTF-16 decoding, and iterator specialization behavior for escape iterators.

## Important APIs/data structures
- Conversions: `u32::from`, `char::from`, `char::try_from`, `char::from_str`.
- Classification: `is_lowercase`, `is_uppercase`, `is_whitespace`, `is_control`, `is_numeric`.
- Case mapping: `to_lowercase`, `to_uppercase`.
- Escaping: `escape_debug`, `escape_default`, `escape_unicode`.
- Encoding/decoding: `encode_utf8`, `encode_utf16`, `len_utf16`, `decode_utf16`.
- Iterator behavior on escaping iterators: `count`, `nth`, `last`, `len`, `size_hint`, `clone`.

## Control flow
- Early tests validate scalar conversion and parsing boundaries, especially surrogate exclusion and `char` range limits.
- Classification and digit-conversion tests assert Unicode-aware behavior on representative code points.
- Lowercase/uppercase tests collect iterator outputs into strings and compare both iterator and display forms.
- Escape tests compare stringified escape sequences for control, printable, combining, private-use, and supplementary characters.
- Encoding tests verify buffer reuse and exact UTF-8/UTF-16 bytes or words.
- Final iterator-specialization tests probe behavior of escape iterators under `count`, `nth`, `last`, and exact-size expectations.

## Dependencies
- Uses `std::convert::TryFrom`, `std::str::FromStr`, `std::{char, str}`.
- Indirectly depends on the Unicode data tables in `src/unicode/unicode_data.rs`.

## Integration points
- Validates the public `char` API surface that many text-processing routines depend on.
- Case-mapping expectations such as `'ß' -> "SS"` and `'İ' -> "i\u{307}"` tie directly to generated Unicode conversion tables.
- UTF encoding/decoding tests protect core string interoperability primitives.

## Risks
- Unicode semantics are version-sensitive; table changes can legitimately alter behavior, so expectations must track the embedded Unicode dataset.
- Multi-code-point case conversions and escape behavior are easy regression points because they mix iterator semantics with Unicode tables.
- The tests are representative rather than exhaustive across all Unicode ranges.

## Test/build signals
- Strong indirect validation of `unicode_data.rs`.
- Covers both data correctness and iterator API contracts for escape adapters.
- Buffer pointer assertions confirm in-place encoding APIs return slices into caller-provided storage.
