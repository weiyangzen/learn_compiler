# Research: sources/llvm-project/clang/test/CodeGen/SystemZ/vec-abi-gnuattr-22.c

Source group: `group-005720-bd48c862d319`
Grouped report: `Docs/researches/groups/group-005720-bd48c862d319_research.md`

## `sources/llvm-project/clang/test/CodeGen/SystemZ/vec-abi-gnuattr-22.c`
- Purpose: positive test for a global pointer to vector, treated conservatively as ABI exposure.
- Important symbols/config: `v4i32 *VecPtr;` plus comment explaining unused pointers are still flagged.
- Dependencies/integration: encodes the project’s conservative policy when pointer dereference/use cannot be proven.
- Risks/study notes: this is deliberately over-approximate; useful when interpreting unexpected module-flag emission.
