# Research: sources/llvm-project/flang/lib/Semantics/compute-offsets.h

## Purpose
This header exposes the semantic layout pass that computes sizes, alignments, and offsets for a `Scope`.

## Important APIs/data structures
The only public API is `void ComputeOffsets(SemanticsContext &, Scope &)`. `SemanticsContext` and `Scope` are forward declared to keep the header lightweight.

## Control flow
The header has no control flow. Callers pass a semantic context and a mutable scope; the implementation recursively computes layout metadata for that scope and its children.

## Dependencies
The header depends only on the `Fortran::semantics` namespace and forward declarations. All heavy dependencies on symbols, target characteristics, runtime descriptors, and evaluate utilities live in the `.cpp` file.

## Integration points
This API is intended for semantic analysis phases that need storage layout before initialization checks or lowering. It mutates scope and symbol metadata, so callers must invoke it after enough type and shape information has been resolved.

## Risks
The function has side effects on the entire scope tree. Repeated calls are guarded in implementation by scope alignment state, so callers should not expect recomputation after mutating layout-relevant data unless that state is managed appropriately.

## Test/build signals
Compilation verifies that users can call the function without including layout internals. Integration tests should inspect semantic diagnostics and generated layout-dependent behavior rather than testing the header directly.
