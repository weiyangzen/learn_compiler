# Research: sources/linux/scripts/livepatch/fix-patch-lines

## Purpose
`fix-patch-lines` is an awk filter that inserts `#line` directives into C/header patch hunks to preserve original `__LINE__` behavior across patched code.

## Important APIs/Data Structures
State variables include `in_hunk`, `skip`, `cur`, `last`, and `need_line_directive`. It parses file headers and unified diff hunk headers.

## Control Flow
For non-C/H files, it passes lines through unchanged. For each C/H hunk, it records the old-file start and end lines. Groups of added/removed lines set `need_line_directive`; the first following context line receives an inserted `+#line <cur>` directive before normal output.

## Dependencies
It depends on awk with `match()` array captures and unified diff format.

## Integration Points
Livepatch build tooling can pipe patches through this script before compiling patched translation units so compiler line numbers map to original source positions.

## Risks
Malformed hunk headers or nonstandard awk implementations can break capture groups. It only handles `.c` and `.h` paths and intentionally skips other file types.

## Test/Build Signals
Pass signal is transformed patch output containing `+#line` after change groups while preserving untouched hunks and non-C/H files.
