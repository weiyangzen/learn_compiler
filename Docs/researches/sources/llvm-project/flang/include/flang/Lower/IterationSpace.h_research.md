# Research: sources/llvm-project/flang/include/flang/Lower/IterationSpace.h

## Purpose
`IterationSpace.h` defines abstractions for implicit and explicit Fortran array iteration spaces used by array expression, WHERE, FORALL, and related lowering.

## Important APIs/Data Structures
- `IterationSpace` carries loop-carried input/output values, element result, and current index vector.
- `GenerateElementalArrayFunc` is a closure returning an `ExtendedValue` for a given iteration space.
- `StackableConstructExpr<A>` manages nested construct stacks and maps front-end expressions to elemental generation closures.
- `ImplicitIterSpace` tracks WHERE mask expressions and their temporary variables/shapes/headers.
- `ExplicitIterSpace` tracks FORALL concurrent controls, array bases, array loads, loop nests, loop-carried values, cleanup, and assignment counters.
- `ExplicitSpaceArrayBases` identifies array bases as symbols, components, or array refs and has DenseMap support.

## Control Flow
Implicit contexts grow and shrink stack frames around WHERE constructs, collect mask expressions, bind lowered expressions to closures, and clear cached state when the outermost frame exits. Explicit contexts have a two-phase lifecycle: analysis pushes levels, collects control symbols and array bases, and records assignments; code generation enters/leaves active contexts, creates array loads, builds loop nests from stored lambdas, threads output arrays through loop arguments, and later emits merge stores.

## Dependencies
The header depends on evaluate symbol tools, statement context, symbol map, FIR builder values, MLIR values/types, LLVM dense maps/small vectors/raw streams, and FIR array/do-loop ops by declaration.

## Integration Points
The lowering bridge uses these classes to implement Fortran array assignment semantics, WHERE copy-in/copy-out mask handling, FORALL explicit iteration, and array update merge stores. It integrates with `SymMap` for loop variables and with FIR array load/merge-store operations.

## Risks
Correct SSA threading of output arrays through nested loops and conditionals is delicate. Failing to clear context stacks can leak statement temporaries or expression bindings across constructs. The explicit-space helpers depend on stable hashing/equality of front-end array-base identities.

## Test/Build Signals
Tests should exercise WHERE/ELSEWHERE masks, nested WHERE, FORALL assignments, array expressions with explicit control variables, merge-store generation, and nested loop cleanup. Debug dump/operator declarations also need build coverage.
