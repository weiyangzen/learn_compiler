# Research: sources/llvm-project/clang/lib/CIR/Lowering/DirectToLLVM/LowerToLLVM.cpp

Source group: `group-004870-f1a4ba5c6b3f`
Grouped report: `Docs/researches/groups/group-004870-f1a4ba5c6b3f_research.md`

## `sources/llvm-project/clang/lib/CIR/Lowering/DirectToLLVM/LowerToLLVM.cpp`
- Purpose: main CIR-to-LLVM dialect lowering implementation, plus the top-level pass pipeline that eventually translates an MLIR `ModuleOp` into `llvm::Module`.
- Important symbols: `convertTypeForMemory`, `emitFromMemory`, `emitToMemory`, `prepareTypeConverter`, `rewriteCallOrInvoke`, `ConvertCIRToLLVMPass`, `buildCtorDtorList`, `buildGlobalAnnotationsVar`, `lowerDirectlyFromCIRToLLVMIR`. The generated lowering pattern list comes from `CIRLowering.inc`.
- Dependencies: heavy MLIR conversion stack (`LLVM`, `OpenMP`, dialect conversion, translation APIs), CIR dialect/types/attrs/passes, `LoweringHelpers.cpp`, `MissingFeatures`, and LLVM support/data structures.
- Integration role: this is the central bridge from CIR semantics to LLVM dialect ops. It lowers constants, globals, calls, control flow, atomics, exceptions, vectors, complex numbers, bitfields, inline asm, TLS, vtables/VTTs, and module metadata before handing off to MLIR’s LLVM IR exporter.
- Risks: many paths are guarded by `assert(!MissingFeatures::...)` or explicit `emitError`/`failure`, so unsupported features fail hard rather than degrading gracefully. Several cases are explicitly NYI (`AwaitOp`, non-array `GetElementOp`, some intrinsic/ABI corners). Bool memory-vs-scalar representation is specially handled, which is a common source of subtle load/store bugs.
- Study notes: the file is easiest to read in layers: helpers and type conversion first, then attribute/global lowering, then per-op `matchAndRewrite` patterns, then pass assembly in `runOnOperation`, then the final `lowerDirectlyFromCIRToLLVMIR` entrypoint.
