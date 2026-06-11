# Research: sources/llvm-project/llvm/include/llvm/Transforms/Coroutines/CoroInstr.h

Source group: `group-006243-71d4991b28f5`
Grouped report: `Docs/researches/groups/group-006243-71d4991b28f5_research.md`

## `sources/llvm-project/llvm/include/llvm/Transforms/Coroutines/CoroInstr.h`
Purpose: typed wrapper classes around coroutine intrinsics/calls to make `isa`/`cast`/`dyn_cast` usage ergonomic in coroutine passes. Important symbols: many wrappers such as `CoroSubFnInst`, `AnyCoroIdInst`, `CoroIdInst`, retcon/async id forms, begin/save/promise/suspend/end/frame/alloca helpers, plus well-formedness checks on selected wrappers. Dependencies: IR intrinsic APIs, `Compiler.h`, raw streams. Integration role: core convenience layer used throughout coroutine analyses and transforms instead of raw `IntrinsicInst` argument indexing. Risks/study notes: class hierarchy is non-virtual and relies on LLVM casting discipline; several helpers assume structural invariants and `assert`/`llvm_unreachable` if violated, so malformed IR can trip debug-only crashes before graceful errors.
