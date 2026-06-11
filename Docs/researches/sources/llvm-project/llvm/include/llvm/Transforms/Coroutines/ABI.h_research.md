# Research: sources/llvm-project/llvm/include/llvm/Transforms/Coroutines/ABI.h

Source group: `group-006243-71d4991b28f5`
Grouped report: `Docs/researches/groups/group-006243-71d4991b28f5_research.md`

## `sources/llvm-project/llvm/include/llvm/Transforms/Coroutines/ABI.h`
Purpose: object-oriented coroutine lowering ABI abstraction and built-in implementations. Important symbols: `coro::BaseABI` with `init`, `buildCoroutineFrame`, `splitCoroutine`; concrete `SwitchABI`, `AsyncABI`, `AnyRetconABI`. Dependencies: `TargetTransformInfo`, `CoroShape`, materialization utilities, suspend-crossing analysis. Integration role: strategy layer used by coroutine lowering passes, especially `CoroSplit`, to adapt lowering to switch/async/retcon conventions or custom ABIs. Risks/study notes: comments distinguish enum-level ABI selection from subclass customization via `coro.begin.custom.abi`; `BaseABI` owns the rematerialization callback contract.
