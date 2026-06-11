# Research: sources/llvm-project/clang/test/Analysis/live-variables.cpp

Source group: `group-005042-8bcd702b37d3`
Grouped report: `Docs/researches/groups/group-005042-8bcd702b37d3_research.md`

## `sources/llvm-project/clang/test/Analysis/live-variables.cpp`
- Purpose: targeted regression for live-variable computation in the presence of short-circuit operators wrapped by `ExprWithCleanups`.
- Key configuration: `core`, expected no diagnostics.
- Important symbols: class `B` with destructor, `foo()`, and `test()` with `p != 0 && getBool() && foo().m && getBool()`.
- Dependencies: non-trivial destructor forces cleanup-wrapped expression shape.
- Integration role: ensures liveness stays correct enough that dereference `*p` is not falsely flagged inside the guarded branch.
- Risks/study notes: comment ties the case to PR18159 and CFG special-casing for short-circuit logic.
