# Research: sources/llvm-project/flang/lib/Lower/OpenMP/Decomposer.cpp

## Purpose
`Decomposer.cpp` breaks compound OpenMP directives into queues of leaf unit constructs with the clauses applicable to each leaf. It is a thin Flang adapter around LLVM's generic OpenMP construct decomposition template.

## Important APIs/Data Structures
- Internal `ConstructDecomposition` wraps `tomp::ConstructDecompositionT`.
- `UnitConstruct` is a directive plus typed clause list, and `ConstructQueue` is a list of those units.
- Public functions implemented here are `operator<<`, `buildConstructQueue`, `matchLeafSequence`, and `isLastItemInQueue`.
- Adapter hooks provide `getBaseObject` and `getLoopIterVar` to the generic decomposition engine.

## Control Flow
`buildConstructQueue` constructs `ConstructDecomposition`, asserts decomposition produced output, verifies every output directive is a leaf, fills missing clause source locations from the original directive source, and returns the queue. `matchLeafSequence` compares the expected leaf directives for a directive against the remaining queue items using `zip_longest`, requiring exact length and order. `isLastItemInQueue` checks whether an iterator is the final queue item.

## Dependencies
The file depends on typed OpenMP clauses, OpenMP lowering utilities, PFT builder loop helpers, semantic context, MLIR module OpenMP version attributes, LLVM OpenMP directive metadata, and LLVM's `ConstructDecompositionT`.

## Integration Points
Higher-level OpenMP lowering calls `buildConstructQueue` for potentially compound constructs before creating MLIR operations. The generic decomposition algorithm calls back into Flang for base-object extraction and associated loop iteration variable discovery. Later queue consumers can print unit constructs or match expected leaf sequences for combined-directive lowering decisions.

## Risks
Correctness depends heavily on LLVM's decomposition metadata and on the OpenMP version stored in the MLIR module. Missing source propagation would degrade diagnostics for synthesized clauses. `getLoopIterVar` only returns an object when `getIterationVariableSymbol(eval)` succeeds, so decomposition rules relying on loop IVs depend on PFT evaluation shape.

## Test/Build Signals
Tests should cover compound constructs decomposing into the expected leaf order and clause distribution, including loop constructs whose iteration variable affects privatization/decomposition. Build coverage requires the LLVM OpenMP decomposition template and MLIR OpenMP version attribute API.
