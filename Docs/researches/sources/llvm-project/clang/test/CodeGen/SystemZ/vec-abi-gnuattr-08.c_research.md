# Research: sources/llvm-project/clang/test/CodeGen/SystemZ/vec-abi-gnuattr-08.c

Source group: `group-005720-bd48c862d319`
Grouped report: `Docs/researches/groups/group-005720-bd48c862d319_research.md`

## `sources/llvm-project/clang/test/CodeGen/SystemZ/vec-abi-gnuattr-08.c`
- Purpose: positive test for structs containing vector members passed externally.
- Important symbols/config: `struct S { int A; v4i32 B; };`, external `bar(struct S)`, local aggregate init in `foo()`.
- Dependencies/integration: exposure logic must recurse into record fields.
- Risks/study notes: record traversal is a recurring theme; missing nested-field inspection would incorrectly suppress the flag.
