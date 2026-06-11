# Research: sources/llvm-project/clang/test/Driver/aix-gsplit-dwarf.c

Source group: `group-005804-93a01b56ec26`
Grouped report: `Docs/researches/groups/group-005804-93a01b56ec26_research.md`

## `sources/llvm-project/clang/test/Driver/aix-gsplit-dwarf.c`
Purpose: verifies `-gsplit-dwarf` is rejected on AIX with a target-specific error for both 32- and 64-bit targets. Integration role: keeps unsupported debug-format policy explicit. Risk is low; only diagnostic text changes will move it.
