# Research: sources/llvm-project/flang/lib/Optimizer/OpenACC/Transforms/ACCDeclareActionConversion.cpp

## Purpose
This pass materializes OpenACC declare action semantics for Fortran allocatable and pointer variables. Lowering leaves `acc.declare_action` attributes on allocation/deallocation-related FIR operations and emits recipe functions; this pass inserts calls to the appropriate recipe functions before or after those operations.

## Important APIs and Data Structures
- `ACCDeclareActionConversion` derives from the generated `ACCDeclareActionConversionBase`.
- `isSupportedDeclareActionRuntime(StringRef)` recognizes FIR runtime calls for pointer and allocatable allocate/deallocate variants.
- The pass consumes `acc::DeclareActionAttr`, including `preAlloc`, `postAlloc`, `preDealloc`, and `postDealloc` symbol references.
- It uses `fir::LazySymbolTable`, `func::FuncOp`, `fir::CallOp`, and `fir::acc::getOriginalDef`.

## Control Flow
`runOnOperation` walks the module, finds operations with the OpenACC declare-action attribute, and skips empty attributes. For each non-null action symbol, it resolves the recipe function, marks it with the declare-action unit attribute if needed, chooses insertion before the original operation for pre-actions and after for post-actions, computes the recipe argument if the callee expects one, and emits a `fir.call`.

Argument discovery is operation-specific: `fir.store` contributes its memref, `fir.box_addr` contributes its value, and supported FIR runtime calls contribute their first box-address argument. Box values are traced back through `fir.load` and `getOriginalDef`, with a final one-level `fir.convert` look-through for typed box references expected by recipes.

## Dependencies
The pass depends on FIR operations/types, OpenACC pass declarations and utilities, lazy symbol lookup, Fortran runtime entry-name macros, MLIR func/OpenACC dialects, and LLVM string switching. It assumes declare-action recipe functions already exist in the module.

## Integration Points
It runs after lowering has attached `acc.declare_action` attributes and emitted the recipe functions. It feeds later FIR/OpenACC lowering by replacing declarative metadata on allocation/deallocation operations with explicit calls. The inserted calls target private recipe functions and the recipe functions themselves are marked so later filtering can recognize them as declare-action support.

## Risks
The pass is intentionally narrow: unsupported operation shapes fail with emitted errors or assertions. Runtime-call handling assumes the first argument is a box address and that the callee name is one of the supported Fortran runtime allocation routines. Type mismatch recovery only handles a single defining `fir.convert`; more complex value chains produce an error. The module walk mutates IR while walking, so correctness depends on insertion not invalidating traversal in harmful ways.

## Test and Build Signals
The transform is compiled in `FIROpenACCTransforms`. Tests should cover pre/post allocation and deallocation calls, recipe functions with and without arguments, runtime pointer/allocatable calls, typed box ref recovery through `fir.convert`, and error paths for bad callee symbols or unsupported attributed operations.
