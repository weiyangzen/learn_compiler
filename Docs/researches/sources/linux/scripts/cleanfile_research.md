# Research: sources/linux/scripts/cleanfile

## Purpose
`cleanfile` rewrites text files to remove trailing whitespace, collapse space-tab sequences to canonical tab alignment, drop trailing blank lines, and report lines that exceed a configurable visual width.

## Important APIs/Data Structures
The main helpers are `clean_space_tabs($)` and `strwidth($)`. Runtime state includes `$max_width`, `@files`, `@lines`, `@blanks`, byte counters, and per-line width calculations. The script opens each file read/write with `+<` and `binmode`.

## Control Flow
It parses `-width`/`-w`, then processes each file. A first pass rejects files containing NUL bytes. A second pass strips trailing spaces/tabs/carriage returns, normalizes tabs, buffers blank lines, emits only non-final blanks, reports long lines, and rewrites/truncates the file only if byte counts changed.

## Dependencies
It is a Perl script using `warnings`, `bytes`, and `File::Basename`. It relies only on local filesystem access and Perl's read/write/truncate primitives.

## Integration Points
This is a kernel developer hygiene tool for cleaning individual text files before patch submission. It complements patch-oriented tooling such as `cleanpatch` and style checkers, but it edits source files directly.

## Risks
The operation is intentionally destructive: whitespace and final blank lines are rewritten in place. Binary detection only checks for NUL bytes, so unusual encodings or generated text-like data may still be modified. Width accounting uses characters after disabling `bytes` inside helpers, so multi-byte display width may not match terminal rendering.

## Test/Build Signals
Signals are stderr file names, long-line warnings, and changed file content only when byte totals differ. Tests should cover trailing spaces, space-tab alignment, final blank stripping, binary NUL rejection, and custom width thresholds.
