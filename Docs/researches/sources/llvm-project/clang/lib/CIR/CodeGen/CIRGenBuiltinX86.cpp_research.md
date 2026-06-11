# Research: sources/llvm-project/clang/lib/CIR/CodeGen/CIRGenBuiltinX86.cpp

Source group: `group-004858-613fb4d125b0`
Grouped report: `Docs/researches/groups/group-004858-613fb4d125b0_research.md`

## `sources/llvm-project/clang/lib/CIR/CodeGen/CIRGenBuiltinX86.cpp`
Purpose: x86/x86_64 builtin lowering for CIR. The file is a large dispatcher from Clang builtin IDs to either native CIR ops (`VecShuffleOp`, `SqrtOp`, `AtomicFenceOp`, `CpuIdOp`, etc.) or named intrinsic calls that later lower further.

Important symbols/configuration:
- `CIRGenFunction::emitX86BuiltinExpr` is the entry point; it evaluates builtin operands, tracks ICE requirements from `ASTContext::GetBuiltinType`, and switches on `builtinID`.
- Helper families:
  - mask/vector helpers: `getMaskVecValue`, `emitX86Select`, `emitX86ScalarSelect`, `emitX86MaskLogic`, `emitX86MaskAddLogic`, `emitX86MaskTest`, `emitX86MaskedCompare`, `emitX86MaskedCompareResult`
  - shuffle/permutation helpers: `emitPshufWord`, `computeFullLaneShuffleMask`, `emitVecInsert`
  - intrinsic wrappers: `emitPrefetch`, `emitX86CompressStore`, `emitX86CompressExpand`, `emitX86FunnelShift`, `emitX86Muldq`, `emitX86CvtF16ToFloatExpr`, `emitX86Fpclass`, `emitX86Aes`, `emitX86Aeswide`, `emitEncodeKey`
  - FP compare adaptation: `emitVectorFCmp` works around CIR lacking unordered x86 predicates by optionally inverting ordered comparisons.
- Heavy use of `cir::MissingFeatures::*` assertions and explicit `cgm.errorNYI(...)` gates visible throughout.

Dependencies:
- Core CIR codegen types: `CIRGenBuilder`, `CIRGenFunction`, `CIRGenModule`
- Clang builtin tables: `clang/Basic/Builtins.h`, `TargetBuiltins.h`
- CIR dialect ops/types/attrs: vector, cast, compare, record, pointer, atomic fence, prefetch
- Data-layout-sensitive logic via `cgm.getDataLayout()`

Integration role:
- Sits between semantic builtin IDs and CIR/MLIR emission.
- Encodes ABI- and ISA-specific details such as mask width handling, lane-local shuffle semantics, split 64-bit xsave masks, CUDA-like structured intrinsic returns, and memory alignment for masked loads/stores.
- Several builtins are lowered to structured return records and explicit stores, so later passes must preserve the intended result layout.

Risks:
- Coverage is incomplete; many builtins still error as NYI, including CPU feature queries, many masked stores, several compares, pternlog, carry/borrow ops, and others.
- Some helpers rely on constant operands without much fallback, e.g. `emitVecInsert`, many immediate-driven shuffles, SAE/rounding checks.
- Comments note semantic gaps: unordered FP compares are emulated via inversion; `undef` builtins are lowered as zero; aggregate mask reshaping for `<8` lanes depends on shuffle patterns.
- Potential bug surface in argument ordering/typing for helpers that reconstruct records or masks; e.g. `emitX86CompressExpand` computes `maskValue` from `inputVector`, which is non-obvious and worth tracing carefully.

Study notes:
- Read this by helper cluster, not by the full switch.
- The main pattern is: normalize operands into CIR-friendly vector/mask form, emit a CIR op or named intrinsic, then bitcast/select/store back into x86 builtin ABI shape.
- Good anchors for understanding style: masked compare flow, funnel shift lowering, AES/encodekey structured returns, and masked load/store handling.
