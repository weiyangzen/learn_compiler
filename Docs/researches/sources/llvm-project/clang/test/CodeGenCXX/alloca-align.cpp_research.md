# Research: sources/llvm-project/clang/test/CodeGenCXX/alloca-align.cpp

Source group: `group-005779-f4b4783ba563`
Grouped report: `Docs/researches/groups/group-005779-f4b4783ba563_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/alloca-align.cpp`
- Purpose: Confirms stack allocations honor aggregate/member alignment, including temporary materialization and returned aggregates.
- Key points: `s0` contains a member aligned to 16, so temporaries in `f0`/`f1` require `alloca %struct.s0, align 16`; `f2` returns `s1` and checks its stack slot alignment is 2. Study note: this is a compact example of member-driven complete-object stack alignment.
