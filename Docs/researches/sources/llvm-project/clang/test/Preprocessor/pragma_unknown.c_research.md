# Research: sources/llvm-project/clang/test/Preprocessor/pragma_unknown.c

Source group: `group-006027-01c34e4e47d1`
Grouped report: `Docs/researches/groups/group-006027-01c34e4e47d1_research.md`

## `sources/llvm-project/clang/test/Preprocessor/pragma_unknown.c`
Purpose: checks diagnostics and `-E` output for unknown pragmas and recognized `#pragma STDC` variants. Important constructs are `#pragma foo bar`, `STDC FP_CONTRACT`, `STDC CX_LIMITED_RANGE`, malformed variants, and unknown `STDC` namespace uses. Integration role: validates that macro arguments are not expanded for unknown pragmas and that known STDC pragmas are parsed/diagnosed appropriately. Study note: it mixes semantic warnings with printer round-tripping of the original pragma text.
