# Research: sources/llvm-project/clang/test/FixIt/fixit-suffix.c

Source group: `group-005822-cf9227a9e93f`
Grouped report: `Docs/researches/groups/group-005822-cf9227a9e93f_research.md`

## `sources/llvm-project/clang/test/FixIt/fixit-suffix.c`
Purpose: verifies `-fixit=<suffix>` writes sidecar output preserving original extension chain. Symbols/config: `_Complex cd;`, temp file `.extrasuffix`. Deps/integration: output naming logic for rewritten files. Risks/study: file-name transformation, not language behavior, is under test.
