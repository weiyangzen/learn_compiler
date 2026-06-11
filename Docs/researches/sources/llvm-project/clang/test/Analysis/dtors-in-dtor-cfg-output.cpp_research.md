# Research: sources/llvm-project/clang/test/Analysis/dtors-in-dtor-cfg-output.cpp

Source group: `group-005040-d1077d9820b9`
Grouped report: `Docs/researches/groups/group-005040-d1077d9820b9_research.md`

## `sources/llvm-project/clang/test/Analysis/dtors-in-dtor-cfg-output.cpp`
- Purpose: CFG dump test for destructor ordering, using `debug.DumpCFG` plus `FileCheck`.
- Important symbols: `A`, virtual-base classes `B`/`C`, `TestOrder`, and `TestArray`; `CHECK` lines assert emitted CFG elements like member and base destructors.
- Integration/risk notes: validates final destructor sequencing for members, bases, virtual bases, and zero-length arrays; this is structural coverage for CFG generation rather than bug finding.
