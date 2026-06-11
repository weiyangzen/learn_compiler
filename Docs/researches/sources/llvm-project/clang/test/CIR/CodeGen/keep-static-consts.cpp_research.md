# Research: sources/llvm-project/clang/test/CIR/CodeGen/keep-static-consts.cpp

Source group: `group-005058-50371b8b166f`
Grouped report: `Docs/researches/groups/group-005058-50371b8b166f_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/keep-static-consts.cpp`
- Purpose: checks `-fkeep-static-consts` similarly preserves otherwise droppable static/const objects.
- Important symbols: `srcvers`, `b`, `srcvers2`, `N`.
- Dependencies/integration: same `llvm.compiler.used` mechanism as the persistent-storage test, but targeting static const data.
- Risks/study notes: valuable for toolchain/debug/link workflows where unreferenced constants still need emission.
