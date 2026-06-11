# Research: sources/llvm-project/clang/lib/CIR/CodeGen/CIRGenBuiltinAMDGPU.cpp

Source group: `group-004857-d547fa91ab7e`
Grouped report: `Docs/researches/groups/group-004857-d547fa91ab7e_research.md`

## `sources/llvm-project/clang/lib/CIR/CodeGen/CIRGenBuiltinAMDGPU.cpp`
Purpose: AMDGPU builtin lowering for CIR, with a very small implemented subset and a large explicit NYI surface.

- Important symbols: `emitAMDGPUBuiltinExpr` is the sole dispatcher; `emitBinaryExpMaybeConstrainedFPBuiltin` emits binary FP intrinsics while respecting CIR FP-mode plumbing; `emitLogbBuiltin` synthesizes `logb` using `frexp`, record extraction, compares, selects, and constants.
- Dependencies: depends on `CIRGenFunction`, `CIRGenBuilderTy`, `Address`, `cir::RecordType`, `cir::LLVMIntrinsicCallOp`, and builtin IDs from `clang/Basic/TargetBuiltins.h`. Uses LLVM floating semantics objects to materialize `inf`, `-inf`, and zero.
- Integration role: provides target-specific lowering for AMDGPU builtin calls that cannot be handled generically. The implemented cases mostly bridge directly to named AMDGPU intrinsics such as `amdgcn.div.scale`, `amdgcn.div.fmas`, `amdgcn.ds.swizzle`, `amdgcn.readlane`, `amdgcn.readfirstlane`, plus generic `frexp`/`ldexp`.
- Implemented behavior visible here: `div.scale` returns a CIR anonymous record, extracts value and flag, and stores the flag through an output pointer; `div.fmas` is a direct intrinsic call; `logb` is expanded algorithmically instead of using a target intrinsic; `scalbn`/`scalbnf` lower to `ldexp`.
- Risks: coverage is extremely limited relative to the builtin ID list, so most AMDGPU frontend builtins will hard-fail in CIR. `emitBinaryExpMaybeConstrainedFPBuiltin` exposes planned constrained-FP behavior but currently errors if FP-constrained mode is active, so strict FP modes are unsupported. The manual `logb` expansion depends on exact `frexp` result layout and compare/select semantics, which is a correctness hotspot.
- Study notes: this file is easier to read as a “support inventory” than as a feature-complete lowering module. The non-NYI cases show common CIR idioms for target builtins: direct intrinsic emission, struct-return intrinsic unpacking, and algorithmic fallback expansion when no direct target intrinsic is used.
