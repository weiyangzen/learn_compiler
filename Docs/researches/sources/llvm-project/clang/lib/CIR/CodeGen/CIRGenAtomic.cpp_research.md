# Research: sources/llvm-project/clang/lib/CIR/CodeGen/CIRGenAtomic.cpp

Source group: `group-004856-9a84c6ddec95`
Grouped report: `Docs/researches/groups/group-004856-9a84c6ddec95_research.md`

## `sources/llvm-project/clang/lib/CIR/CodeGen/CIRGenAtomic.cpp`

- **Purpose:** Lowers Clang `AtomicExpr` and atomic loads/stores into CIR/MLIR ops. It handles C11/GNU/scoped atomic builtins, memory-order normalization, sync-scope mapping, and some atomic object layout concerns through the local `AtomicInfo` helper.
- **Important symbols/configuration:** `AtomicInfo` computes atomic/value type, size, alignment, evaluation kind, and whether the target requires a frontend libcall fallback. Key methods are `emitAtomicLoad`, `emitCopyIntoMemory`, `convertRValueToInt`, `convertToValueOrAtomic`, `createTempAlloca`, and pointer-casting helpers. Top-level control lives in `CIRGenFunction::emitAtomicExpr`, `emitAtomicLoad`, `emitAtomicStore`, and `emitAtomicInit`.
- **Dependencies:** Relies on `CIRGenFunction`, `CIRGenModule`, `Address`, `LValue`, `RValue`, `ASTContext`, `TargetInfo`, and CIR ops like `LoadOp`, `StoreOp`, `AtomicCmpXchgOp`, `AtomicFetchOp`, `AtomicXchgOp`, `AtomicFenceOp`, `SwitchOp`, `CaseOp`, and `IfOp`. Many branches are guarded by `clang/CIR/MissingFeatures.h`.
- **Integration role:** This is the main frontend-to-CIR atomic lowering path. `emitAtomicExprWithMemOrder` and `emitAtomicExprWithDynamicMemOrder` turn runtime memory-order operands into compile-time CIR op variants via switches. `convertSyncScopeToCIR` and the overloaded `emitAtomicOp` do the same for scoped atomics. `emitAtomicStore`/`emitAtomicLoad` are also reusable from non-builtin expression lowering.
- **Risks / incompleteness:** Large portions are NYI: non-simple lvalues, padding-sensitive projections, bitfields, aggregate copies, integer/bitcast conversions through temporaries, frontend atomic libcalls, OpenCL/HIP ops, some sanitization/TBAA paths, and several memory-layout edge cases. `useLibCall` is detected early, but many libcall-required cases currently hard-error. Pointer/int retyping for atomics is delicate and depends on exact size/layout assumptions.
- **Study notes:** The control flow is easiest to follow from `emitAtomicExpr` downward: classify builtin form, materialize temporaries/addresses, normalize pointer arithmetic for pointer atomics, choose direct CIR op vs libcall, normalize memory order/scope, then convert temp memory back to `RValue`. `AtomicInfo` is the layout/representation bridge; the overloaded `emitAtomicOp` family is the operation-selection bridge.
