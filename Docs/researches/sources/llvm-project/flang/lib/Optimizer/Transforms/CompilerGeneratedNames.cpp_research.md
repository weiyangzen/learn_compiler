# Research: sources/llvm-project/flang/lib/Optimizer/Transforms/CompilerGeneratedNames.cpp

## Purpose
`CompilerGeneratedNames.cpp` normalizes compiler-generated, non-external uniqued symbol names by replacing special symbols in `func.func`, `fir.global`, and GPU module symbols. The goal is to make internal compiler names acceptable to later lowering or object formats while preserving external-facing names for the external name conversion pass.

## Important APIs/Data Structures
- `CompilerGeneratedNamesConversionPass` is the generated module pass.
- `fir::NameUniquer::deconstruct` classifies symbol names.
- `fir::NameUniquer::isExternalFacingUniquedName` prevents external symbols from being rewritten here.
- `fir::NameUniquer::replaceSpecialSymbols` computes the replacement spelling.
- `remappings` maps original `StringAttr` root references to new `FlatSymbolRefAttr` values.

## Control Flow
The pass scans top-level module body operations and nested `gpu.module` body operations. For each function, global, or GPU function with a compiler-generated non-external uniqued name, it replaces the symbol name and records a remapping. If any remapping exists, it walks all nested operations and updates attributes whose value is a `SymbolRefAttr` with a root reference that was renamed.

## Dependencies
The file depends on FIR ops and support helpers, `NameUniquer`, MLIR symbol table APIs, `func.func`, `fir.global`, and GPU module/function operations.

## Integration Points
This pass complements `ExternalNameConversion`: internal compiler-generated names are sanitized here, while external-facing Fortran names are mangled there. CUDA transforms such as late CUF op conversion account for the possibility that managed companion globals have already gone through this pass.

## Risks
Only direct `SymbolRefAttr` attributes are updated; symbol references inside arrays or more complex attributes are not handled here. The scan covers module and one level of GPU module body, so new symbol-bearing containers would need explicit support. The pass assumes every processed symbol has a `sym_name` string attribute.

## Test/Build Signals
Tests should cover renamed internal functions/globals, references updated on call/address operations, GPU module contents, and no change for external-facing uniqued names. Verifier success after renaming is the main build signal because dangling symbol references would be caught quickly.
