# Research: sources/linux/scripts/cleanpatch

## Purpose
`cleanpatch` cleans whitespace only in added lines of unified patch hunks. It trims trailing whitespace, normalizes space-tab sequences, removes added blank lines at hunk ends, and adjusts hunk headers when trailing added blanks are removed.

## Important APIs/Data Structures
It shares `clean_space_tabs($)` and `strwidth($)` logic with `cleanfile`. Hunk state is tracked through `$in_hunk`, `$minus_lines`, `$plus_lines`, `@hunk_lines`, and `$err`. Output is staged in `@lines` before rewriting.

## Control Flow
The script parses width options, rejects non-files and NUL-containing binary files, then scans patch text. Outside hunks it copies lines unchanged except for recognizing `@@ -a,b +c,d @@` headers. Inside hunks it decrements plus/minus counters by prefix, cleans `+` lines, validates hunk length, removes trailing added blank lines, updates the plus length in the header, and finally writes changes if no malformed hunk was detected.

## Dependencies
It is Perl with `warnings`, `bytes`, and `File::Basename`. It depends on unified diff syntax and direct read/write/truncate filesystem APIs.

## Integration Points
This script is useful before sending kernel patches, where only newly added lines should be normalized. It can be paired with `checkpatch.pl`, but unlike a linter it mutates the patch file.

## Risks
The hunk parser is narrow: malformed or nonstandard diffs abort cleaning. It assumes hunk headers include explicit line counts. It only cleans added lines, not context or removed lines, and width warnings are based on its own visual-width logic. In-place modification can corrupt a patch if interrupted between write and truncate.

## Test/Build Signals
Expected signals are no "malformed patch" messages, updated hunk headers when added blank lines are removed, and long-line warnings for added lines. Regression cases should include multi-hunk patches, pure additions, zero-length hunks, and binary-file rejection.
