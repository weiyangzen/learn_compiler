# Research: sources/llvm-project/clang/test/Analysis/loop-widening-ignore-static-methods.cpp

Source group: `group-005042-8bcd702b37d3`
Grouped report: `Docs/researches/groups/group-005042-8bcd702b37d3_research.md`

## `sources/llvm-project/clang/test/Analysis/loop-widening-ignore-static-methods.cpp`
- Purpose: no-diagnostic assertion regression ensuring loop widening ignores static methods.
- Key configuration: `widen-loops=true`, `-analyzer-max-loop 2`, `REQUIRES: asserts`.
- Important symbols: `Test::foo()` containing `for(;;){}`.
- Dependencies: assertion-enabled builds only.
- Integration role: protects widening code from walking/static-method assumptions that previously triggered assertions.
- Risks/study notes: this is a pure no-crash/no-assert guard.
