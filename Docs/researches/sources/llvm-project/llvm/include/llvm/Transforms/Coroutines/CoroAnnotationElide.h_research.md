# Research: sources/llvm-project/llvm/include/llvm/Transforms/Coroutines/CoroAnnotationElide.h

Source group: `group-006243-71d4991b28f5`
Grouped report: `Docs/researches/groups/group-006243-71d4991b28f5_research.md`

## `sources/llvm-project/llvm/include/llvm/Transforms/Coroutines/CoroAnnotationElide.h`
Purpose: CGSCC pass to replace annotated safe coroutine calls with `.noalloc` variants. Important symbol: `CoroAnnotationElidePass::run(...)`. Dependencies: CGSCC pass manager and lazy call graph. Integration role: interprocedural coroutine optimization that moves callee frame allocation into the caller when annotations allow it. Risks/study notes: comment makes the safety contract annotation-based (`coro_elide_safe`), so correctness depends on front-end/runtime guarantees not shown here.
