# Research: sources/llvm-project/llvm/include/llvm/Transforms/Coroutines/CoroSplit.h

Source group: `group-006243-71d4991b28f5`
Grouped report: `Docs/researches/groups/group-006243-71d4991b28f5_research.md`

## `sources/llvm-project/llvm/include/llvm/Transforms/Coroutines/CoroSplit.h`
Purpose: CGSCC pass that builds coroutine frames and outlines resume/destroy/continuation pieces. Important symbols: `CoroSplitPass`, `BaseABITy` factory type, multiple constructors for optimization/materialization/custom-ABI configuration, `run`, and public fields `CreateAndInitABI`, `OptimizeFrame`. Dependencies: CGSCC/lazy call graph APIs and coroutine `ABI.h`. Integration role: main coroutine lowering pass that turns coroutine IR into concrete state-machine style code. Risks/study notes: support for custom ABI generators is first-class; frame optimization depends on a pass-level boolean rather than hidden global state.
