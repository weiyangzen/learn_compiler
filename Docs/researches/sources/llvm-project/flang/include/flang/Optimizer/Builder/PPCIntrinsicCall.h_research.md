# Research: sources/llvm-project/flang/include/flang/Optimizer/Builder/PPCIntrinsicCall.h

## Purpose
`PPCIntrinsicCall.h` extends the generic intrinsic lowering machinery with PowerPC-specific vector and MMA intrinsic support. It defines enum families and helper routines used to share lowering logic across large groups of related PPC intrinsics.

## Important APIs/Data Structures
`VecOp` enumerates shared vector intrinsic operation families such as add, compare, load, store, merge, permute, shift, splat, and endian-sensitive load/store groups. `MMAOp` enumerates PowerPC MMA operations, and `MMAHandlerOp` describes generic handler behavior such as substituting subroutines with functions or reversing arguments on little-endian targets. `VecTypeInfo` records vector element type and length and converts between FIR vector and MLIR vector types. Helper functions derive vector types and convert vector arguments. `PPCIntrinsicLibrary` derives from `IntrinsicLibrary` and declares PPC-specific handlers such as `genVecAbs`, templated vector arithmetic/compare/convert/load/store/shift/splat handlers, MMA handling, and `genMtfsf`. Lookup APIs are `findPPCIntrinsicHandler` and `checkPPCMathOperationsRange`.

## Control Flow
PPC intrinsic lowering first finds a PPC handler by name. Handlers inspect or convert FIR vector operands to MLIR vectors, account for target vector element ordering, then generate operations or runtime/intrinsic calls. MMA subroutine forms may be rewritten according to `MMAHandlerOp`.

## Dependencies
The header depends on Flang static multimap support, generic `IntrinsicCall.h`, MLIR math dialect, FIR vector types, and generic intrinsic helper functions such as `getConvertedElementType`.

## Integration Points
This is a target-specific extension point for the generic intrinsic table. It plugs into intrinsic lookup and math operation range checking so PPC names can be lowered alongside standard Fortran intrinsics.

## Risks
PowerPC vector semantics are sensitive to element type signedness, vector length, endian element order, and ABI differences between FIR vectors and MLIR vectors. MMA operations have many variants, increasing table/handler mismatch risk.

## Test/Build Signals
Signals include PPC-specific Flang lowering tests for vector arithmetic, compare, permute, load/store, splat, endian-sensitive operations, and MMA forms. Cross-target build coverage is important because these handlers depend on target assumptions that non-PPC tests may not exercise.
