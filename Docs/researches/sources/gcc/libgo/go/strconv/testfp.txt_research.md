# Research: sources/gcc/libgo/go/strconv/testfp.txt

## Purpose
This file is another path to the same style of floating-point conversion fixture corpus used by `strconv`. It serves as a line-oriented source of expected parse/format results for tricky IEEE rounding cases, including decimal-to-binary `%b` conversions and binary-to-decimal `%e` formatting.

## Important APIs/Data Structures
No executable APIs are defined here. The essential data contract is the documented four-field format:
- floating type
- format verb/precision
- input literal
- expected output string

Comment blocks segment the corpus into tables for `< 1/2 ULP` and `> 1/2 ULP` stress inputs, for both 53-bit and 24-bit binary precision.

## Control Flow
The file itself has no control flow. A consuming test reads each non-comment line, interprets the input literal according to the type and format, computes a formatted output, and compares it against the stored expected string. The comments imply some tests likely iterate table-by-table for debugging, but the on-disk contract is simply sequential.

## Dependencies
- `strconv` test logic that recognizes the four-column grammar.
- Correct implementation of Go’s binary scientific `%b` formatting and decimal scientific formatting.
- IEEE-754 rounding semantics for single- and double-precision values.

## Integration Points
- Intended for automated regression tests, not runtime use.
- Because this path differs from `strconv/testdata/testfp.txt` while the content shape is the same, the repository likely supports multiple test loaders or historical path compatibility.

## Risks
- Duplicate corpora across paths can drift if only one copy is updated.
- These are precision-boundary cases, so even small algorithmic changes can generate many failures.
- The corpus contains some adjusted values for denormal handling, and that embedded rationale is easy to overlook if the file is copied mechanically.

## Test/Build Signals
- The file header defines the grammar and cites a known academic stress dataset, which is a strong signal of intentional conformance testing.
- Presence outside the `testdata` directory suggests some build or test code may refer to this alternate path directly, making it important to keep both locations coherent.
