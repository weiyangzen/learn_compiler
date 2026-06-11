# Research: sources/llvm-project/clang/test/FixIt/Inputs/nullability.h

Source group: `group-005821-fe87a50a23da`
Grouped report: `Docs/researches/groups/group-005821-fe87a50a23da_research.md`

## `sources/llvm-project/clang/test/FixIt/Inputs/nullability.h`
Companion input fixture for C nullability fix-its. It covers array parameters with empty, sized, and `*` bounds plus a macro-generated pointer case that intentionally must not get fix-its on either macro definition or expansion. Study note: this file mostly documents the policy boundary for safe automatic edits.
