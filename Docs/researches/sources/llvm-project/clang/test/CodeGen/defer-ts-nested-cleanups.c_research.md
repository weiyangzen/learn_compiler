# Research: sources/llvm-project/clang/test/CodeGen/defer-ts-nested-cleanups.c

Source group: `group-005766-8fbf96395fc4`
Grouped report: `Docs/researches/groups/group-005766-8fbf96395fc4_research.md`

## `sources/llvm-project/clang/test/CodeGen/defer-ts-nested-cleanups.c`
Purpose: checks nested `_Defer` blocks preserve `cleanup.dest.slot` correctly under optimized IR with lifetime intrinsics. Functions `f1` and `f2` depend on `g()` and carefully matched control-flow labels; integration role is cleanup-stack lowering correctness, with main risk being cleanup destination clobbering during nested deferred loops.
