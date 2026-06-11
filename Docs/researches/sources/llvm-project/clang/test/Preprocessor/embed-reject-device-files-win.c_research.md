# Research: sources/llvm-project/clang/test/Preprocessor/embed-reject-device-files-win.c

Source group: `group-006023-feef051617d2`
Grouped report: `Docs/researches/groups/group-006023-feef051617d2_research.md`

## `sources/llvm-project/clang/test/Preprocessor/embed-reject-device-files-win.c`
Purpose: Windows counterpart for rejecting device-file embedding. Important symbols/configuration: `#embed "NUL" limit(1)` with `REQUIRES: system-windows`. Dependencies: Windows special-file detection. Integration role: same safety boundary as Linux test. Risks: platform naming quirks. Study notes: only `NUL` is covered here.
