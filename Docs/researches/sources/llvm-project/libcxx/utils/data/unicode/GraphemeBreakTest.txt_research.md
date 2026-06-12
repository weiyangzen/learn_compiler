# Research: sources/llvm-project/libcxx/utils/data/unicode/GraphemeBreakTest.txt

## Purpose

`GraphemeBreakTest.txt` is the Unicode Character Database conformance dataset for the default grapheme cluster boundary algorithm. This checked-in copy identifies itself as `GraphemeBreakTest-16.0.0.txt`, dated `2024-05-02`, and contains the official sample strings used to verify whether an implementation places extended grapheme cluster boundaries correctly.

Within libc++, this file is not runtime source code. It is source data for `libcxx/utils/generate_extended_grapheme_cluster_test.py`, which turns Unicode conformance cases into generated libc++ tests. It anchors expected behavior for segmentation-sensitive text features against Unicode 16.0.0 data.

## Important APIs/Data Structures

The file format is line-oriented test data:

- `÷` marks a permitted grapheme break boundary.
- `×` marks a position where no break is permitted.
- Hexadecimal scalar values such as `0020`, `0308`, `1F1E6`, or `0915` are Unicode code points in the tested string.
- Comments after `#` carry explanatory metadata: character names, Grapheme_Cluster_Break property values, and rule numbers such as `[3.0]`, `[9.0]`, `[9.1]`, `[9.2]`, `[9.3]`, `[11.0]`, `[12.0]`, `[13.0]`, and `[999.0]`.
- Header comments document the syntax and warn that the comments are descriptive and may change.

Conceptually, each non-comment test line encodes two related structures: the sequence of code points to feed to a grapheme boundary implementation, and the expected boundary map between and around those code points.

## Control Flow

The file itself has no executable control flow. The consuming generator is expected to scan it from top to bottom, skip blank/comment-only lines, parse each test line before the optional `#` comment, collect code points, and derive the expected boundary decisions from the ordered `÷` and `×` markers.

The dataset begins with broad pairwise combinations among representative Grapheme_Cluster_Break classes, then ends with targeted multi-code-point cases. Those targeted cases exercise CR/LF handling, combining marks, zero-width joiners, Hangul syllable composition rules, regional-indicator pairing, emoji modifier and extended pictographic sequences, prepend behavior, spacing marks, and Indic conjunct-linking sequences.

## Dependencies

This data depends on the Unicode Character Database and Unicode text segmentation rules. The header cites Unicode terms, UCD documentation, and the GraphemeBreakTest rule table. It must remain synchronized with adjacent Unicode data files used by libc++ generation, especially `GraphemeBreakProperty.txt` and `emoji-data.txt`, because the test expectations rely on the same property taxonomy as the generated segmentation tables.

The README in the same directory names `libcxx/utils/generate_extended_grapheme_cluster_test.py` as this file's direct consumer and documents the Unicode upstream URL used to refresh it.

## Integration Points

The primary integration point is the libc++ Unicode generation workflow. After refreshing Unicode data, building the `libcxx-generate-files` target should regenerate derived Unicode artifacts, including tests built from this conformance file.

Generated tests from this dataset integrate with libc++'s validation of extended grapheme cluster logic. The file also indirectly constrains any generated lookup tables or segmentation state machines: if those tables change, these cases should still produce exactly the break and non-break pattern encoded here.

## Risks

The largest risk is version skew. Updating only this file without updating `GraphemeBreakProperty.txt`, `emoji-data.txt`, and related generated files can create inconsistent rules and false test failures.

Parsing must treat the `÷` and `×` markers as the source of truth. The comments are useful for diagnostics but the file explicitly says comment format can change, so a fragile consumer that depends on exact comment text is risky.

The file uses non-ASCII marker characters and Unicode copyright text. Tooling must read it as UTF-8 and preserve marker characters during updates.

The rule surface is broad. Cases near the end cover stateful behavior such as regional indicator parity, ZWJ plus extended pictographic sequences, and Indic conjunct linking. A parser or generator that only handles adjacent binary properties without context can miss these cases.

## Test/Build Signals

The file declares `# Lines: 1093` near EOF and the checked-in file has 1,121 total lines including comments and footer. That footer is a useful quick sanity check after refreshes.

Useful validation signals include successful parsing by `libcxx/utils/generate_extended_grapheme_cluster_test.py`, successful generation through the `libcxx-generate-files` target, and passing libc++ tests that exercise generated extended grapheme cluster conformance cases. A minimal data-integrity check should confirm that every active test line alternates boundary markers and hex code points, starts with a boundary marker, and ends with a boundary marker.
