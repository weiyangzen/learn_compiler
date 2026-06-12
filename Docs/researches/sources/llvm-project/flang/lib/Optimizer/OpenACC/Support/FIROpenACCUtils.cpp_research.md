# Research: sources/llvm-project/flang/lib/Optimizer/OpenACC/Support/FIROpenACCUtils.cpp

## Purpose
This file implements FIR-specific utilities used by OpenACC lowering and transformations. It bridges FIR/HLFIR values with MLIR OpenACC concepts by deriving source variable names, generating stable recipe symbol names, creating private/firstprivate/reduction recipes for Fortran variables, and tracing OpenACC values back to original FIR definitions.

## Important APIs and Data Structures
- `fir::acc::getVariableName(Value, bool)` walks FIR, HLFIR, and view-like operations to recover a source-like variable name, optionally demangling FIR unique names.
- `fir::acc::areAllBoundsConstant(ArrayRef<Value>)` validates whether OpenACC `DataBoundsOp` values carry compile-time bounds.
- `fir::acc::getRecipeName(...)` builds recipe names from `RecipeKind`, FIR type strings, optional-variable metadata, bounds, and reduction operator names.
- `fir::acc::createOrGetPrivateRecipe`, `createOrGetFirstprivateRecipe`, and `createOrGetReductionRecipe` create module-level `acc.private.recipe`, `acc.firstprivate.recipe`, and `acc.reduction.recipe` symbols or reuse existing symbols.
- `fir::acc::getOriginalDef(Value, bool)` strips block argument forwarding, FIR converts, declares, and view-like operations to find a more canonical source value.
- Internal helpers include `getReductionInitValue`, `getRecipeBounds`, `addRecipeBoundsArgs`, `genRecipeOp`, and `genRecipeCombinerOrCopyRegion`.

## Control Flow
`getVariableName` special-cases integer constants, then repeatedly rewrites the examined value through operations such as `fir.rebox`, `fir.embox`, `fir.load`, `fir.box_addr`, array coordinates, field coordinates, HLFIR designators, declare ops, allocas, and view-like operations. It appends array-index suffixes and falls back to generic OpenACC name extraction if FIR-specific naming fails.

Recipe creation first derives variable metadata from the value's `acc::MappableType`, computes a deterministic recipe name, checks the parent `ModuleOp` symbol table, and then calls `genRecipeOp` if no existing recipe is found. `genRecipeOp` builds init and optional destroy regions; firstprivate and reduction recipes then add copy or combiner regions respectively.

## Dependencies
The file depends on FIR builder/type/name utilities, HLFIR ops, OpenACC dialect ops and utilities, arithmetic identity helpers, MLIR view-like interfaces, and LLVM `TypeSwitch`/string streams. Recipe generation relies on interfaces attached to FIR types through the OpenACC extension registration layer.

## Integration Points
OpenACC passes call these helpers when constructing or canonicalizing data clause recipes. The generated recipe symbols are consumed by OpenACC private, firstprivate, and reduction operations. `getOriginalDef` is used by passes that must compare declared Fortran variables with transformed FIR values, including declare-action conversion and firstprivate-map optimization.

## Risks
The name and recipe-generation logic assumes FIR type support through `acc::MappableType`; unsupported or missing interface registration trips assertions. Dynamic bounds require extra recipe block arguments, so incorrect bound ordering would break recipe body semantics. Reduction initialization uses `arith::AtomicRMWKind` identity values and has explicit support only for known OpenACC reduction operators. `getVariableName` is best-effort and can return fallback or partial names for unrecognized defining ops.

## Test and Build Signals
This code is built through the OpenACC support library rather than the transform CMake file in this group. Useful tests would check FIR/HLFIR variable-name recovery, recipe symbol reuse, optional-variable recipe naming, constant and dynamic bounds, reduction identities for integer/real/complex/logical types, and `getOriginalDef` behavior across compute-region block arguments and declare/view operations.
