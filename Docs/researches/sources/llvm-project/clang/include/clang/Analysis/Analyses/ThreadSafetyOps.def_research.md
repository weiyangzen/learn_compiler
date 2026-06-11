# Research: sources/llvm-project/clang/include/clang/Analysis/Analyses/ThreadSafetyOps.def

Source group: `group-004778-9df78a290a8f`
Grouped report: `Docs/researches/groups/group-004778-9df78a290a8f_research.md`

## `sources/llvm-project/clang/include/clang/Analysis/Analyses/ThreadSafetyOps.def`
- Purpose: X-macro opcode list for the thread-safety typed intermediate language.
- Important symbols: defines the ordered opcode inventory used to generate `TIL_Opcode` enums, traversal dispatch, and pretty-printing cases.
- Dependencies/integration: included by `ThreadSafetyTIL.h` and `ThreadSafetyTraverse.h`; covers core terms, CFG/SSA terms, terminators, and pseudo-terms.
- Risks/study notes: order matters because other code derives enum ranges such as `COP_Min`/`COP_Max` and generates switch arms from this file.
