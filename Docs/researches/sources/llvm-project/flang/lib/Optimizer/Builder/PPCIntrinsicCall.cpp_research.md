# Research: sources/llvm-project/flang/lib/Optimizer/Builder/PPCIntrinsicCall.cpp

## Purpose

This file implements PowerPC-specific intrinsic lowering for Flang's FIR intrinsic library. It maps Fortran-visible `__ppc_*` intrinsic names to FIR/MLIR operations, LLVM intrinsic declarations, explicit vector operations, memory loads/stores, and MMA accumulator/vector-pair/vector-quad handling.

## Important APIs/data structures

The dispatch tables are `ppcHandlers` for custom intrinsic generators and `ppcMathOperations` for math-style operations resolved through a static multimap. Public lookup helpers include `findPPCIntrinsicHandler` and `checkPPCMathOperationsRange`. `PPCIntrinsicLibrary` methods implement generators such as `genMtfsf`, `genVecAbs`, `genVecAddAndMulSubXor`, compare/select/merge/shift/splat/load/store variants, `genMmaIntr`, `genVecStore`, and `genVecXStore`.

Important enum-driven structures include `VecOp`, `MMAOp`, and `MMAHandlerOp` from the corresponding header. Helper type builders such as `genMmaVpFuncType`, `genMmaVqFuncType`, `genMmaDisassembleFuncType`, and `getMmaIrFuncType` construct MLIR signatures for PowerPC MMA LLVM intrinsics. Vector type metadata is represented through helper APIs such as `getVecTypeFromFir`, `VecTypeInfo`, and conversion helpers from the intrinsic library infrastructure.

## Control flow

Lowering begins with a name lookup. Simple math cases are selected from `ppcMathOperations` and lowered through generic math or libcall generation. Custom cases in `ppcHandlers` dispatch to templated `PPCIntrinsicLibrary` methods with argument passing conventions declared per intrinsic.

Most vector generators extract unboxed argument bases, convert FIR vector types to MLIR vector types, emit either MLIR arithmetic/vector ops or a declared LLVM intrinsic call, then convert the result back to the expected FIR vector type. Load and store generators compute effective addresses by adding offsets, select the correct LLVM intrinsic or direct FIR store form, and adjust vector element ordering when little-endian targets require big-endian element layout compatibility.

MMA lowering maps `MMAOp` values to exact LLVM intrinsic names and function types. `genMmaIntr` adapts subroutine-like interfaces into function calls when needed, optionally reverses argument order on little-endian targets for selected forms, converts vector/integer arguments to the intrinsic ABI, emits the call, and stores the result into the first argument for result-by-address forms.

## Dependencies

The file depends on `PPCIntrinsicCall.h`, generic intrinsic library machinery, `FIRBuilder`, `MutableBox`, target-triple access, lowering options from `AbstractConverter`, MLIR `index` and `vector` dialects, and FIR/vector type conversion helpers. It emits both FIR operations and MLIR arithmetic/vector operations, plus declarations for many `llvm.ppc.*`, `llvm.fma.*`, and `llvm.fabs.*` intrinsics.

## Integration points

This is the PowerPC extension point for `IntrinsicCall.cpp` and the general intrinsic lookup mechanism. It also integrates with target options controlling native versus big-endian vector element order on little-endian PowerPC. The generated intrinsic names and signatures must match LLVM's PowerPC backend expectations.

## Risks

The dispatch tables must remain sorted and synchronized with the lookup comparators and static multimap verification. Vector element ordering is subtle: incorrect use of `isBEVecElemOrderOnLE`, `isNativeVecElemOrderOnLE`, or reversal helpers changes observable lane behavior. MMA signatures are large switch tables, so missing or mismatched cases can produce wrong ABI calls. Many code paths assume scalar or vector argument categories through asserts or `llvm_unreachable`, making unsupported type combinations hard failures.

## Test/build signals

Useful tests include FIR/LLVM IR checks for each custom handler family: arithmetic vectors, comparisons, splats, permutes, loads/stores, endian-specific variants, and MMA assemble/disassemble/GER operations. PowerPC big-endian and little-endian test configurations should both be covered, including the lowering option for native vector element order. Build signals include table sort/static assertion success and MLIR verification of vector bitcasts, intrinsic function types, and store alignment attributes.
