# Research: sources/llvm-project/clang/test/Index/fix-its.c

Source group: `group-005829-6ad39068cf29`
Grouped report: `Docs/researches/groups/group-005829-6ad39068cf29_research.md`

## `sources/llvm-project/clang/test/Index/fix-its.c`
Purpose: diagnostic/fix-it propagation test through a macro-wrapped `printf` format mismatch. Integration: the key contract is that libclang preserves the warning and replacement range (`"%lu"`) even when the call is inside `MACRO(...)`.
