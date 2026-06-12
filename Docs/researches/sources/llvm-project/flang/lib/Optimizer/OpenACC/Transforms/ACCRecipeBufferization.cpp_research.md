# Research: sources/llvm-project/flang/lib/Optimizer/OpenACC/Transforms/ACCRecipeBufferization.cpp

## Purpose
This pass bufferizes OpenACC recipes whose type is a FIR box. It rewrites those recipes to operate on `fir.ref<fir.box<T>>` instead of yielding or passing `fir.box<T>` directly, then updates private/firstprivate/reduction uses in compute operations.

## Important APIs and Data Structures
- `ACCRecipeBufferization` derives from generated `ACCRecipeBufferizationBase`.
- `BufferizeInterface::mustBufferize` maps `fir::BaseBoxType` to `fir::ReferenceType`.
- `bufferizeRegionArgsAndYields` updates region argument types, inserts loads for existing uses, and stores yielded box values in temporary memory.
- `updateRecipeUse<OpTy>` updates `acc.private`, `acc.firstprivate`, or `acc.reduction` operations that reference a changed recipe.

## Control Flow
The pass walks the module for `acc.private.recipe`, `acc.firstprivate.recipe`, and `acc.reduction.recipe` operations. For each recipe with a box type, it changes the recipe type attribute to a reference-to-box, bufferizes init/copy/combiner/destroy regions as applicable, and records the recipe symbol name. A second module walk visits OpenACC loop/parallel/serial compute operations and updates matching private, firstprivate, and reduction clause operations by placing the original variable in memory, changing operand/result types, and inserting loads for non-compute users.

## Dependencies
The pass depends on FIR load/store/alloca operations, OpenACC recipe and compute operations, MLIR symbol/name behavior, and generated OpenACC pass definitions. It uses type switching to handle multiple recipe and compute op classes.

## Integration Points
Recipe bufferization sits between FIR-aware recipe generation and later OpenACC lowering stages that expect descriptor values to live in memory. It directly mutates recipe definitions and all clause uses within `acc.loop`, `acc.parallel`, and `acc.serial`.

## Risks
The pass only recognizes FIR base box types and a fixed set of compute/recipe operations. Users outside those expected operands may be missed. `updateRecipeUse` inserts an alloca after the original value and changes `accVar` type in place, so verifier constraints around OpenACC operands and uses must remain synchronized. Region rewrite inserts loads at the region start, which assumes that is a valid dominance point for all replaced argument uses.

## Test and Build Signals
The pass is part of `FIROpenACCTransforms`. Tests should verify each recipe kind, init/copy/combiner/destroy region rewrites, compute operand updates for private/firstprivate/reduction clauses, non-box recipe no-ops, and verifier-clean IR after bufferization.
