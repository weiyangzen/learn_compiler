# Research: sources/llvm-project/flang/include/flang/Optimizer/OpenMP/Passes.h

## Purpose
`OpenMP/Passes.h` declares Flang OpenMP pass entry points and helper APIs for OpenMP-specific lowering decisions.

## Important APIs/data structures
Generated pass declarations and registration functions are included through `flang/Optimizer/OpenMP/Passes.h.inc`. Additional APIs are `shouldUseWorkshareLowering(mlir::Operation *)` and `createDoConcurrentConversionPass(bool mapToDevice)`.

## Control flow
The header exposes declarations only. Pipeline code registers or instantiates OpenMP passes, and lowering logic can query whether a given operation should be lowered under OpenMP workshare semantics.

## Dependencies
It depends on `OpenMP/Utils.h`, MLIR func ops, builtin ops, pass APIs, and pass registry support.

## Integration points
`Pipelines.h` includes this header to construct OpenMP FIR pipelines. The `DoConcurrentMappingKind` enum from `Utils.h` supports pass options generated from `Passes.td`.

## Risks
Generated declarations must stay synchronized with TableGen pass definitions. Helper decisions like `shouldUseWorkshareLowering` affect semantic lowering of workshare constructs and require targeted tests.

## Test/build signals
Build coverage confirms generated include availability. Pass registration and FIR/OpenMP lowering tests should cover workshare decisions and `do concurrent` conversion.
