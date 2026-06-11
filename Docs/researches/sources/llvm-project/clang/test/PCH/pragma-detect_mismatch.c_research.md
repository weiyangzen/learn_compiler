# Research: sources/llvm-project/clang/test/PCH/pragma-detect_mismatch.c

Source group: `group-006019-712e0a0755ad`
Grouped report: `Docs/researches/groups/group-006019-712e0a0755ad_research.md`

## `sources/llvm-project/clang/test/PCH/pragma-detect_mismatch.c`
Purpose: same pattern as `pragma-comment.c`, but for `#pragma detect_mismatch("FruitKind", "Jaboticaba")`. The check string `/FAILIFMISMATCH:"FruitKind=Jaboticaba"` proves the pragma’s linker option survives PCH load. Risk is pragma state being dropped because it has no immediate AST declaration anchor.
