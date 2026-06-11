# Research: sources/llvm-project/clang/test/Sema/attr-coldhot.c

Source group: `group-006048-b2057e6615c2`
Grouped report: `Docs/researches/groups/group-006048-b2057e6615c2_research.md`

## `sources/llvm-project/clang/test/Sema/attr-coldhot.c`
Purpose: verifies `__hot__`/`__cold__` attachment rules and mutual exclusion. Important configuration is plain `-verify`; symbols are minimal functions/variables chosen to trigger wrong-subject warnings and conflicting redeclaration errors. Integration role: regression coverage for attribute merging across declarations and duplicate/conflicting optimization hints. Study note: both orders are tested so diagnostics remain symmetric.
