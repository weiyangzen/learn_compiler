# Research: sources/llvm-project/clang/test/CodeGen/SystemZ/vec-abi-gnuattr-21.c

Source group: `group-005720-bd48c862d319`
Grouped report: `Docs/researches/groups/group-005720-bd48c862d319_research.md`

## `sources/llvm-project/clang/test/CodeGen/SystemZ/vec-abi-gnuattr-21.c`
- Purpose: positive test for a globally visible struct with zero-length vector array member.
- Important symbols/config: `struct S { int A; v4i32 B[0]; } s;`.
- Dependencies/integration: detector must treat flexible/zero-length vector storage as ABI-relevant.
- Risks/study notes: array length zero is a classic edge case for type walkers.
