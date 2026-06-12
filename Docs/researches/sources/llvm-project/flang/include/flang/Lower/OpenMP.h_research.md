# Research: sources/llvm-project/flang/include/flang/Lower/OpenMP.h

## Purpose
`OpenMP.h` declares the public lowering interface and selected helpers for Fortran OpenMP executable and declarative constructs.

## Important APIs/Data Structures
- `OMPDeferredDeclareTargetInfo` stores deferred declare-target capture/device information and the referenced symbol.
- `genOpenMPTerminator`, `genOpenMPConstruct`, and `genOpenMPDeclarativeConstruct` are top-level lowering hooks.
- Symbol-property helpers lower threadprivate and declare-target properties.
- Deferred declare-target functions gather and later mark functions.
- `genOpenMPRequires` and `materializeOpenMPDeclareMappers` handle module/global OpenMP metadata.

## Control Flow
The bridge dispatches OpenMP parser constructs to the top-level generation functions. Declarative handling may gather deferred declare-target records before the referenced operations exist, then later mark matching functions. Mapper materialization can operate globally or recursively from a provided scope.

## Dependencies
The header depends on LLVM small vectors, MLIR operation/location and OpenMP dialect enums, FIR builder, parser OpenMP nodes, semantic symbols/scopes/context, PFT evaluations/variables, and `SymMap`.

## Integration Points
It connects Flang semantic OpenMP annotations and parser constructs to MLIR OpenMP dialect operations. It also participates in global/module processing through requires, declare target, threadprivate, and declare mapper support.

## Risks
Deferred declare-target handling can miss or over-mark functions if symbol matching is wrong. Device declare-target detection depends on semantic and evaluation context. Mapper materialization from imported modules must avoid duplicates while covering recursively visible scopes.

## Test/Build Signals
Tests should cover executable constructs, declarative constructs, threadprivate globals, declare target/link/to, requires clauses, imported declare mappers, and target construct detection. Build coverage catches OpenMP dialect enum or parser API drift.
