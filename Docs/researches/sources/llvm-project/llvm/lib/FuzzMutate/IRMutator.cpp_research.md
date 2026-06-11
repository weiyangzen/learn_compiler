# Research: sources/llvm-project/llvm/lib/FuzzMutate/IRMutator.cpp

Source group: `group-006342-a98abfa2a7d5`
Grouped report: `Docs/researches/groups/group-006342-a98abfa2a7d5_research.md`

## `sources/llvm-project/llvm/lib/FuzzMutate/IRMutator.cpp`
- Purpose: core IR mutation engine plus module parse/serialize helpers for LLVM bitcode fuzzing.
- Important symbols:
  - `IRMutationStrategy::mutate` overloads select progressively narrower scopes: module -> function -> basic block -> instruction range.
  - `IRMutator::mutateModule`: builds `RandomIRBuilder`, computes current size, weights registered strategies, and executes one chosen strategy.
  - `eliminateDeadCode`: runs `DCEPass` through a `FunctionPassManager` after destructive/injective mutations.
  - `InjectorIRStrategy`: chooses operations from `Operations` and inserts them before legal insertion points.
  - `InstDeleterIRStrategy`, `InstModificationIRStrategy`, `InsertFunctionStrategy`, `InsertCFGStrategy`, `InsertPHIStrategy`, `SinkInstructionStrategy`, `ShuffleBlockStrategy`: distinct mutation families covering deletion, flag/predicate rewrites, call insertion, CFG expansion, PHI insertion, use sinking, and dependency-preserving block shuffling.
  - `parseModule`, `writeModule`, `parseAndVerify`: corpus I/O helpers around bitcode parsing, serialization, and verifier checks.
- Dependencies: LLVM IR core types, verifier, bitcode reader/writer, DCE, basic block utils, AMDGPU intrinsic definitions, pass instrumentation, and the local `Operations`/`RandomIRBuilder` abstractions.
- Integration role: this file is the main mutator orchestration layer; `Operations.cpp` describes primitive ops, `RandomIRBuilder.cpp` manufactures sources/sinks, and this file decides when and where to apply them.
- Risks:
  - several mutations intentionally skate near IR validity boundaries, so correctness depends heavily on helper predicates and post-verification;
  - unsupported cases are explicitly filtered for calls/ABI metadata, but the filters are incomplete by design;
  - `InsertCFGStrategy` and `ShuffleBlockStrategy` rewrite control/data flow directly and are highest-risk for verifier failures.
- Study notes:
  - `getEffectiveTerminator`/`getInsertionRange` encode special-case insertion rules around `musttail` and AMDGPU chain intrinsics.
  - Size-aware weighting in `InstDeleterIRStrategy` is a control knob to keep corpora under libFuzzer size ceilings.
  - `parseModule` returns a fresh empty module for tiny inputs instead of failing, which is useful for empty-corpus bootstrapping.
