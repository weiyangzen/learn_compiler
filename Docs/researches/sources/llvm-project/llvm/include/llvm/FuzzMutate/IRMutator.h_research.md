# Research: sources/llvm-project/llvm/include/llvm/FuzzMutate/IRMutator.h

Source group: `group-006197-d14106ea24d3`
Grouped report: `Docs/researches/groups/group-006197-d14106ea24d3_research.md`

## `sources/llvm-project/llvm/include/llvm/FuzzMutate/IRMutator.h`
- Purpose: top-level IR mutation framework for fuzzing LLVM bitcode/modules.
- Important symbols: `IRMutationStrategy` virtual interface; `IRMutator` with `AllowedTypes`, strategy list, `getModuleSize`, `mutateModule`; concrete strategies such as `InjectorIRStrategy`, `InstDeleterIRStrategy`, `InstModificationIRStrategy`, `InsertFunctionStrategy`, `InsertCFGStrategy`, `InsertPHIStrategy`, `SinkInstructionStrategy`, `ShuffleBlockStrategy`; helpers `parseModule`, `writeModule`, `parseAndVerify`.
- Dependencies: ties together `OpDescriptor`, `RandomIRBuilder`, LLVM IR classes, and `llvm_unreachable`. Uses `std::function`, `std::optional`, `unique_ptr`, `vector`.
- Integration role: this is the main orchestration API for IR fuzzing. Strategies define localized mutation logic while `IRMutator` handles weighted selection and module-size budgeting.
- Risks: strategy selection depends on weight heuristics, so poor weights can starve useful mutations; several comments imply size-control and validity constraints are heuristic rather than guaranteed; parsing/writing helpers are fuzzer-facing and must tolerate malformed input.
- Study notes: the base class defaults to forwarding mutations down the IR hierarchy, so missing overrides matter. `InsertCFGStrategy` is the most structurally invasive piece in this header; serialization helpers are separate from mutation itself.
