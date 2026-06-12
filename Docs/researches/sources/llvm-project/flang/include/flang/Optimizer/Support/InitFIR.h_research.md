# Research: sources/llvm-project/flang/include/flang/Optimizer/Support/InitFIR.h

## Purpose
`InitFIR.h` declares and defines initialization helpers that register/load the dialects, extensions, and passes needed by Flang FIR/HLFIR tools.

## Important APIs/data structures
Macros define `FLANG_NONCODEGEN_DIALECT_LIST`, `FLANG_CODEGEN_DIALECT_LIST`, and `FLANG_DIALECT_LIST`. APIs include `registerNonCodegenDialects`, `registerDialects`, `addFIRExtensions`, `loadNonCodegenDialects`, `loadDialects`, `registerMLIRPassesForFortranTools`, and `registerLLVMTranslation`.

## Control flow
Registry helpers insert dialects and extension hooks into an `mlir::DialectRegistry`. Load helpers append the registry to an MLIR context and force-load dialects needed by lowering. `addFIRExtensions` registers FIR inliner, FIR-to-LLVM translation, CUF translation, and OpenACC/OpenMP extensions. Pass registration installs the subset of MLIR passes used by Fortran tools.

## Dependencies
The header includes FIR, HLFIR, CUF, MIF, OpenACC/OpenMP extension hooks, many MLIR dialects, conversion/transformation pass registrations, and LLVM/MLIR translation support.

## Integration points
Compiler tools call these helpers before constructing FIR, parsing/printing IR, running pass pipelines, or lowering to LLVM. It is the main setup point for FIR dialect availability and extension registration.

## Risks
Omitting a dialect from the lists can make valid IR fail to parse or generation fail at lowering time. Registering extensions too late prevents external models from being active. The dialect list must track all dialects produced by lowering and transformations.

## Test/build signals
A tool startup or parsing test that loads FIR/HLFIR/OpenACC/OpenMP/CUF/MIF IR is a strong signal. Translation tests to LLVM verify `registerLLVMTranslation` and codegen dialect setup.
