# Research: sources/llvm-project/clang/test/CodeGen/SystemZ/vec-abi-gnuattr-18.c

Source group: `group-005720-bd48c862d319`
Grouped report: `Docs/researches/groups/group-005720-bd48c862d319_research.md`

## `sources/llvm-project/clang/test/CodeGen/SystemZ/vec-abi-gnuattr-18.c`
- Purpose: positive test for a globally visible array of structs containing vector members.
- Important symbols/config: `struct S { int i; v4i32 Var; }; struct S Arr[16];`.
- Dependencies/integration: requires recursive type scanning through array -> struct -> vector member.
- Risks/study notes: deep type-walk coverage; easy place for “stop at array” bugs.
