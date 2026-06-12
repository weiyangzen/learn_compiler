# Research: sources/llvm-project/flang/lib/Optimizer/Transforms/ExternalNameConversion.cpp

## Purpose
`ExternalNameConversion.cpp` converts external-facing Fortran uniqued names to external assembly names, including common block names and GPU-contained symbols. It also updates symbol references after renaming and preserves the original internal name on functions.

## Important APIs/Data Structures
- `ExternalNameConversionPass` is the generated module pass.
- `mangleExternalName` handles blank common block naming and delegates normal external naming to `Fortran::common::GetExternalAssemblyName`.
- `processSymbolRef` rewrites symbol references, preserving nested `gpu.launch_func` root/leaf structure.
- `remappings` maps old symbol names to new flat symbol references.

## Control Flow
The pass builds a module symbol table and scans top-level functions/globals plus nested GPU module functions/globals/GPU functions. For each external-facing uniqued name, it computes the external name and renames the symbol. Private functions that would conflict with a common block are skipped when they are not directly called. Function ops also receive the original symbol in `fir::getInternalFuncNameAttrName`. The pass then walks all nested operations and updates both direct `SymbolRefAttr` attributes and arrays containing symbol references.

## Dependencies
The file depends on FIR ops/support, `NameUniquer`, Fortran common naming helpers, MLIR symbol tables, func and GPU dialect operations, and `fir::CallOp`/`func::CallOp` detection for direct call conflict handling.

## Integration Points
This pass is the external-symbol counterpart to `CompilerGeneratedNamesConversion`. It should run before final code generation so function and global symbol names match Fortran ABI expectations, while existing FIR/MLIR symbol users remain valid.

## Risks
Conflict handling is specialized to private functions colliding with common block globals and direct call detection; procedure-pointer or type-specification uses intentionally cause the rename to be skipped. Adding new attributes that carry symbol references in nested aggregate forms beyond arrays may require more update logic. GPU launch references require special nested symbol preservation.

## Test/Build Signals
Tests should cover module procedures, common block globals, blank common naming, append-underscore behavior, private function/common conflicts, GPU module symbols, `gpu.launch_func` references, and symbol references inside array attributes. Verifier success after renaming is a core signal.
