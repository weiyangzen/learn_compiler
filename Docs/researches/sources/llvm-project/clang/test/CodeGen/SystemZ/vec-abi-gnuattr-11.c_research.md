# Research: sources/llvm-project/clang/test/CodeGen/SystemZ/vec-abi-gnuattr-11.c

Source group: `group-005720-bd48c862d319`
Grouped report: `Docs/researches/groups/group-005720-bd48c862d319_research.md`

## `sources/llvm-project/clang/test/CodeGen/SystemZ/vec-abi-gnuattr-11.c`
- Purpose: positive test for vector varargs exposure through a global pointer-to-pointer-to-function.
- Important symbols/config: `void (**bar)(int N, ...);`, `(**bar)(0, Var);`.
- Dependencies/integration: type traversal must handle multiple pointer layers and variadic signatures.
- Risks/study notes: stresses indirection handling; useful against simplistic direct-call-only detectors.
