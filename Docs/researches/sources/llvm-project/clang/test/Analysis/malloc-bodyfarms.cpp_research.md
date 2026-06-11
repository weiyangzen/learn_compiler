# Research: sources/llvm-project/clang/test/Analysis/malloc-bodyfarms.cpp

Source group: `group-005042-8bcd702b37d3`
Grouped report: `Docs/researches/groups/group-005042-8bcd702b37d3_research.md`

## `sources/llvm-project/clang/test/Analysis/malloc-bodyfarms.cpp`
- Purpose: C++ analog of body-farm stability testing using `std::call_once`.
- Key configuration: `core,unix`.
- Important symbols: local `std::once_flag`, `call_once`, `callee`, and leak tests.
- Dependencies: body-farm or special modeling for `std::call_once`.
- Integration role: ensures modeled concurrency helper calls do not free or invalidate tracked heap memory spuriously.
- Risks/study notes: like the C version, correctness is that heap state survives the modeled library call unchanged.
