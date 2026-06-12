# Research: sources/llvm-project/flang/include/flang/Optimizer/OpenACC/Support/FIROpenACCUtils.h

## Purpose
`FIROpenACCUtils.h` declares utility functions used by FIR OpenACC support for naming variables/recipes, creating recipes, checking bounds constancy, and tracing values back to original definitions.

## Important APIs/data structures
APIs include `getVariableName`, `getRecipeName`, `areAllBoundsConstant`, `createOrGetPrivateRecipe`, `createOrGetFirstprivateRecipe`, `createOrGetReductionRecipe`, and `getOriginalDef`. Recipe APIs work with `mlir::acc::RecipeKind`, FIR/MLIR types, optional variables, bounds, reduction operators, and fast-math attributes.

## Control flow
OpenACC lowering asks for a variable or recipe name, checks whether bounds allow a constant suffix, then creates or reuses a matching private/firstprivate/reduction recipe symbol. `getOriginalDef` walks backward through view/forwarding operations, optional declare operations, and `acc.compute_region` block arguments to recover the source value.

## Dependencies
The header depends on MLIR OpenACC, builders, operations, values, and standard strings.

## Integration points
OpenACC pass implementations and support analysis use these utilities to share naming and source-tracing rules. Recipe bufferization and firstprivate/reduction generation depend on the recipe symbols created here.

## Risks
Recipe naming must be deterministic and collision-resistant across types, bounds, variables, and operators. Over-aggressive source stripping can lose distinctions between partial views, while under-stripping can prevent recipe reuse or mapping optimization.

## Test/build signals
Tests should cover demangled versus mangled names, recipe names with constant and dynamic bounds, recipe creation/reuse, reduction operator suffixes, and original-definition tracing through converts, views, declares, and compute-region arguments.
