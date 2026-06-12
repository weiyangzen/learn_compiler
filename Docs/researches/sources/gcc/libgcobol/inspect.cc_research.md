# Research: sources/gcc/libgcobol/inspect.cc

## Purpose
`inspect.cc` implements the libgcobol runtime support for COBOL `INSPECT` operations. It covers tallying (`FORMAT 1`), replacing (`FORMAT 2`), converting character sets (`FORMAT 4`), forward and backward scans, multi-encoding normalization, and a single-byte-coded fast path for ASCII/EBCDIC-style inputs.

## Important APIs and Data Structures
- Exported runtime entry points are `__gg__inspect_format_1`, `__gg__inspect_format_2`, `__gg__inspect_format_4`, and `__gg__inspect_format_1_sbc`.
- `normalized_operand` is the core normalized representation. It keeps both a byte-oriented `the_characters` string and a UTF-32 vector `the_vectorxxxx`, plus `offset` and `length` measured in characters rather than bytes.
- `comparand` models one parsed inspect rule for the Unicode-aware paths. It stores the destination tally index, operation kind (`bound_*` enum), normalized search and replacement operands, bounded search window markers (`alpha`/`omega` and iterator equivalents), and state for `LEADING`/`FIRST` processing.
- `comparand_sbc` is the reduced version for single-byte-coded fast-path tallying.
- `id_2_result` tracks tally destinations and their accumulated counts before adding them back into identifier-2 fields.
- Helper functions include substring search helpers `funky_find`, `funky_find_wide`, `funky_find_backward`, `funky_find_wide_backward`; normalization helpers `normalize_id`, `normalize_id_sbc`, `normalize_for_inspect_format_4`; figurative-constant adjustment in `match_lengths`; and delimiter-range calculators `the_alpha_and_omega`, `the_alpha_and_omega_sbc`, and `the_alpha_and_omega_backward`.

## Control Flow
- The file starts by normalizing inputs into a common comparison domain. For Unicode-capable paths, `normalize_id` converts source encodings to UTF-32 so `INSPECT` logic can reason in characters rather than raw bytes; for SBC paths, `normalize_id_sbc` keeps data as single-byte strings.
- `FORMAT 1` tallying parses a compact instruction stream: `integers[]` supplies operation counts and bound codes, while `params[]` supplies identifier and delimiter referlets. The runtime builds a flat `comparands` array, then scans identifier-1 either left-to-right or right-to-left depending on the `backward` flag.
- During the scan, each position is first filtered by the per-rule `alpha`/`omega` range derived from `BEFORE` and `AFTER`. A tentative character-sequence match is then checked against the bound mode:
  - `bound_characters_e` counts qualifying positions directly.
  - `bound_all_e` accepts every literal match.
  - `bound_leading_e` keeps state so only contiguous leading matches from the boundary count.
  - `bound_trailing_e` validates that the full remaining region is tiled by the same comparand.
  - `bound_first_e` is rejected in `FORMAT 1` and treated as a compiler bug.
- After scanning, each `id_2_result` is added back into its destination by reading the current numeric field with `__gg__binary_value_from_qualified_field` and storing the updated integer count with `__gg__int128_to_qualified_field`.
- `FORMAT 2` replacement follows the same parser-stream decoding pattern, but on match it mutates `normalized_id_1` in place using `identifier_5`. At the end it converts the UTF-32 working buffer back to the original encoding and copies it into identifier-1.
- `FORMAT 4` conversion is structurally different. It normalizes the input, original set, replacement set, and optional `BEFORE`/`AFTER` delimiters to `std::u32string`, constructs an `unordered_map` from source characters to replacement characters, computes the active conversion window, applies per-character substitutions, and converts the result back into the source encoding.
- `__gg__inspect_format_1_sbc` is a specialized tally fast path for single-byte encodings. It mirrors the forward `FORMAT 1` logic with `std::string` indices instead of UTF-32 iterators.

## Dependencies
- The runtime depends on libgcobol field metadata and conversion APIs, including `cblc_field_t`, `cblc_referlet_t`, `cbl_inspect_bound_t`, encoding tags, `FIGCONST_MASK`, and conversion helpers such as `__gg__get_charmap`, `__gg__iconverter`, `__gg__binary_value_from_qualified_field`, and `__gg__int128_to_qualified_field`.
- Character semantics come from `charmap_t` and related encoding utilities in `charmaps.h`, plus constants like `DEFAULT_32_ENCODING` and `width_of_utf32`.
- The file uses libc and libstdc++ heavily: `memcmp`, `memcpy`, `warnx`, `abort`, STL strings/vectors/stacks/maps, and `std::unordered_map` for `FORMAT 4` conversion.
- Error handling is mostly fail-fast for impossible compiler/runtime states, using `__gg__abort`, `warnx`, and `abort` rather than recoverable status codes.

## Integration Points
- The `integers[]` plus `params[]` calling convention is a strong parser-runtime contract. This file assumes the compiler has already encoded the exact `INSPECT` grammar into bound opcodes, pair counts, and referlet ordering.
- Numeric tally destinations are not local counters only; they are live COBOL fields updated through the same qualified-field conversion APIs used elsewhere in the runtime.
- Encoding-aware normalization is the main integration surface with the broader runtime string subsystem. `INSPECT` does not own character-set logic; it delegates that to charmaps and iconversion services.
- The existence of both Unicode-aware and SBC-specific paths indicates upstream dispatch likely chooses the faster path when encoding guarantees allow it.

## Risks
- The file is large and duplicates substantial logic across forward/backward and Unicode/SBC variants. Behavioral fixes in one path can be missed in the others.
- The parser/runtime interface is positional and implicit. A mismatch in `integers[]` or `params[]` layout would corrupt semantics without any type-level protection.
- `normalize_id` contains delicate NumericDisplay sign normalization, including a special EBCDIC fixup table for negative digits after UTF-32 conversion. That is necessary but easy to break.
- Replacement writes can shrink effective content after encoding conversion, and the code explicitly pads identifier-1 with spaces before converting back. That behavior is intentional but subtle for multibyte encodings.
- `FORMAT 4` assumes replacement and original strings align character-for-character after normalization. Figurative constants and special `ALL` handling add more edge cases around size interpretation.
- Several impossible states trigger `abort()` rather than graceful failure, so malformed compiler output or unexpected enums become process-terminating runtime faults.

## Test and Build Signals
- The file contains extensive commentary tied to ISO wording, IBM COBOL behavior, Micro Focus behavior, and NIST-style examples. That is a strong signal that standards-conformance tests drive this implementation even though the tests are not embedded here.
- There are explicit fast paths and encoding branches, which suggests coverage needs to include UTF-8/UTF-16/UTF-32, ASCII/EBCDIC, NumericDisplay signed fields, figurative constants, and forward/backward delimiter interactions.
- Build-wise, the file assumes wide runtime support: iconversion services, charmap abstractions, `__int128`, and a libc environment that provides `warnx`.
- The lack of small local helper abstractions around the parser-stream decoding means compile success is easy, but semantic regressions would need higher-level runtime tests rather than unit compilation alone.
