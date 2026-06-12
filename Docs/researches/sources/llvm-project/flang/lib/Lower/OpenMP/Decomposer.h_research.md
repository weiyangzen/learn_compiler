# Research: sources/llvm-project/flang/lib/Lower/OpenMP/Decomposer.h

## Purpose
`Decomposer.h` declares the OpenMP compound directive decomposition interface used by Flang lowering. It provides the queue type for leaf constructs and utilities for matching or printing decomposition results.

## Important APIs/Data Structures
- `UnitConstruct` aliases `tomp::DirectiveWithClauses<lower::omp::Clause>`.
- `ConstructQueue` aliases `List<UnitConstruct>`.
- Declares `operator<<` for dumping a unit construct.
- Declares `buildConstructQueue`, `isLastItemInQueue`, and `matchLeafSequence`.

## Control Flow
There is no executable implementation in the header. The comments define the expected flow: take a possibly compound directive plus its clause list, split it into leaf sub-construct work items, and let consumers process the queue in order.

## Dependencies
The header depends on typed OpenMP clauses, MLIR builtin ops for `ModuleOp`, LLVM OpenMP directive enums, LLVM construct decomposition types, and semantic/PFT forward declarations.

## Integration Points
OpenMP lowering includes this header when it needs to decompose combined constructs such as target/teams/parallel/loop combinations. The returned queue is the handoff format between decomposition and actual MLIR operation generation.

## Risks
The type aliases expose LLVM OpenMP template types directly, so upstream template API changes can affect this boundary. Consumers must understand that queue entries are leaf constructs, not arbitrary compound directives. `matchLeafSequence` semantics rely on LLVM's leaf construct metadata matching the queue built by `buildConstructQueue`.

## Test/Build Signals
Compilation verifies compatibility with LLVM OpenMP decomposition headers and MLIR module declarations. Behavioral tests should indirectly validate this header through compound directive lowering and queue matching in OpenMP lowering tests.
