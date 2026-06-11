# Research: sources/llvm-project/clang/test/CodeGen/SystemZ/vec-abi-gnuattr-09b.c

Source group: `group-005720-bd48c862d319`
Grouped report: `Docs/researches/groups/group-005720-bd48c862d319_research.md`

## `sources/llvm-project/clang/test/CodeGen/SystemZ/vec-abi-gnuattr-09b.c`
- Purpose: narrow-vector counterpart to `09`.
- Important symbols/config: `v2i32` variadic argument passed to `bar(int, ...)`.
- Dependencies/integration: same varargs exposure path, but for 8-byte vectors.
- Risks/study notes: prevents width-sensitive gaps in varargs ABI exposure tracking.
