# Research: sources/llvm-project/clang/lib/CodeGen/TargetBuiltins/ARM.cpp

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/llvm-project/clang/lib/CodeGen/TargetBuiltins/ARM.cpp`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/llvm-project/clang/lib/CodeGen/TargetBuiltins/ARM.cpp/chunk-3eb1ad396f92-00001-of-00002_research.md` |
| 2 | 262144-313583 | `Docs/researches/chunks/sources/llvm-project/clang/lib/CodeGen/TargetBuiltins/ARM.cpp/chunk-3eb1ad396f92-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-3eb1ad396f92-00001-of-00002`

## `sources/llvm-project/clang/lib/CodeGen/TargetBuiltins/ARM.cpp`

**Purpose:** This chunk implements Clang CodeGen lowering for ARM, AArch64, NEON, SVE, SME, MVE, CDE, MSVC-compatible intrinsics, special-register access, cache/prefetch, exclusive load/store, CRC, MTE, and related target builtins. It converts Clang builtin IDs and AST `CallExpr`s into LLVM IR operations, LLVM target intrinsics, runtime calls, inline asm, loads/stores, shuffles, casts, and atomics.

**Important symbols/configuration:**
- `translateAarch64ToMsvcIntrin` / `translateArmToMsvcIntrin`: map ARM/AArch64 builtin IDs for MSVC-style bit scan and interlocked intrinsics to `CodeGenFunction::MSVCIntrin`.
- `GetNeonType`, `GetFloatNeonType`: derive LLVM fixed-vector types from `NeonTypeFlags`, including `Float16`, `BFloat16`, `MFloat8`, polynomial types, quad width, ABI bfloat handling, and fast-half availability.
- `EmitNeonCall`, `EmitNeonSplat`, `EmitNeonShiftVector`, `EmitNeonRShiftImm`: core helpers for NEON intrinsic calls, lane splats, immediate shift conversion, and IR-safe full-width right shifts.
- `ARMSIMDIntrinsicMap`, `NEONEquivalentIntrinsicMap`, `AArch64SVEIntrinsicMap`, `AArch64SMEIntrinsicMap`: builtin-to-LLVM-intrinsic dispatch tables. SVE/SME tables are generated through included `.inc`/`.def` files.
- `findARMVectorIntrinsicInMap`: binary-search lookup over sorted intrinsic maps, with debug-only sortedness assertion.
- `EmitCommonNeonBuiltinExpr`: large shared NEON lowering path for ARM and AArch64 overloaded vector builtins.
- `EmitARMBuiltinExpr`, `EmitAArch64BuiltinExpr`: main dispatchers for ARM and AArch64 target builtins.
- `EmitARMMVEBuiltinExpr`, `EmitARMCDEBuiltinExpr`: MVE/CDE lowering, mostly tablegen-generated with handwritten cases for MVE `vld[24]q`/`vst[24]q`.
- SVE helpers: `getEltType`, `getSVEType`, `getSVEPredType`, `EmitSVEPredicateCast`, gather/scatter load/store, struct load/store, tuple create/get/set, reinterpret, duplicate, PMULL, masked load/store.
- SME helpers: `EmitSMELd1St1`, `EmitSMEReadWrite`, `EmitSMEZero`, `EmitSMELdrStr`, `swapCommutativeSMEOperands`.
- Register/system helpers: `EmitSpecialRegisterBuiltin`, `GetValueForARMHint`, `readX18AsPtr`, status register read/write lowering.

**Dependencies:** The code depends heavily on Clang CodeGen internals (`CodeGenFunction`, `CodeGenModule`, `CGBuilderTy`, `Address`, ABI hooks), Clang builtin namespaces (`ARM`, `AArch64`, `NEON`, `SVE`, `SME`), `NeonTypeFlags`/`SVETypeFlags`, LLVM IR types/builders/intrinsics, target parser utilities, and generated builtin codegen files such as `arm_neon.inc`, `arm_sve_builtin_cg.inc`, `arm_sme_builtin_cg.inc`, `arm_mve_builtin_cg.inc`, and `arm_cde_builtin_cg.inc`.

**Integration role:** This file is a target-specific lowering bridge between Clang semantic builtin IDs and LLVM IR. It normalizes overloaded ACLE builtin encodings, folds required immediate operands, chooses target-specific LLVM intrinsic IDs, repairs operand order differences between ACLE and LLVM intrinsics, handles ABI-sensitive pointer/alignment details, and emits fallback IR when no direct intrinsic is appropriate. It also coordinates AArch32/AArch64 differences, including exclusive access width handling, NEON table operations, scalar SISD cases, and platform-specific MSVC builtin behavior.

**Risks:**
- Many cases depend on exact builtin IDs, generated table order, type modifier bits, and operand positions; adding or renaming builtins can silently mis-lower if maps and Sema overload checks drift.
- Immediate shifts need special handling for full-width shifts to avoid LLVM IR undefined behavior; similar logic appears in both NEON and MVE paths.
- Predicate casting for SVE/SME is subtle because ACLE `svbool_t` does not always match the predicate type required by LLVM intrinsics.
- BFloat16, Float16, MFloat8, and Poly128 paths are ABI/type-sensitive; some paths intentionally use integer/vector representations instead of source-level element types.
- Several operations manually rearrange operands or synthesize vectors/structs; off-by-one lane indices or wrong vector widths would produce valid-looking but incorrect IR.
- Visible code includes FIXME/TODO notes around saturating conversions, Poly128 representation, big-endian SVE reinterpretation, and AArch32/AArch64 operand-order inconsistencies.

**Study notes:**
- Read this file as dispatch layers: direct scalar builtins first, then MSVC/MVE/CDE/SVE/SME, then NEON map lookup, then handwritten special cases.
- The “extra NEON argument” is a hidden type discriminator used by overloaded builtins; `HasExtraNeonArgument` must stay aligned with Sema checking.
- `EmitNeonCall` is a key abstraction: it bitcasts operands to intrinsic parameter types and handles constrained FP intrinsic calls.
- SVE lowering is driven by `SVETypeFlags`; most behavior is encoded in flags such as load/store, gather/scatter, merge mode, splat operand, tuple operation, predicate pattern insertion, and FPMR setup.
- For memory builtins, pointer alignment and TBAA metadata are intentionally preserved where visible, especially masked SVE load/store and NEON load/store forms.
- The chunk ends mid-`EmitAArch64BuiltinExpr`, so later AArch64 NEON cases and any file-level trailing definitions are not visible here.

### Chunk 2: `chunk-3eb1ad396f92-00002-of-00002`

## `sources/llvm-project/clang/lib/CodeGen/TargetBuiltins/ARM.cpp`

Partial chunk of Clang CodeGen target builtin lowering for ARM/AArch64, plus BPF builtin emission helpers and a few utility routines.

**Purpose:**  
This code maps many Clang target builtin IDs to LLVM IR operations or LLVM intrinsics. The visible ARM/AArch64 portion is largely NEON lowering: arithmetic, rounding, conversion, loads/stores, lane operations, table lookup, FP8/FPM operations, and feature-probing helpers.

**Important symbols and behavior:**

- `EmitNeonCall(...)` is the central helper used to emit calls to LLVM intrinsics selected from `Intrinsic::...`.
- `BuiltinID` drives a large `switch` over `NEON::BI__builtin_neon_*` constants.
- `Ty`, `VTy`, `HalfTy`, `FloatTy`, `DoubleTy`, `Int*Ty`, `BFloatTy`, `Int8Ty`, and `DefaultPtrTy` are used to construct precise LLVM scalar/vector intrinsic signatures.
- Signedness-sensitive lowering uses `usgn`, for example:
  - `uminp` vs `sminp`
  - `umaxp` vs `smaxp`
  - unsigned vs signed saturating/narrowing/conversion intrinsics.
- Floating-point constrained mode is respected for rounding/sqrt builtins via `Builder.getIsFPConstrained()`, selecting `experimental_constrained_*` intrinsics instead of normal LLVM math intrinsics.
- Memory builtins lower to aligned loads/stores using `PtrOp0.getAlignment()`, including special acquire/release atomic lane forms:
  - `vldap1*_lane_s64` uses acquire load.
  - `vstl1*_lane_s64` uses release store.
- Multi-vector loads/stores use AArch64 NEON intrinsics:
  - `ld2`, `ld3`, `ld4`
  - replicated forms `ld2r`, `ld3r`, `ld4r`
  - lane forms `ld2lane`, `ld3lane`, `ld4lane`
  - stores `st2`, `st3`, `st4` and lane variants.
- Shuffle-producing builtins `vtrn`, `vuzp`, and `vzip` are implemented directly with `CreateShuffleVector` and stores to result aggregate slots.
- FP8/FPM-related builtins lower through helpers such as:
  - `EmitFP8NeonCall`
  - `EmitFP8NeonCvtCall`
  - `EmitFP8NeonFDOTCall`
  - `EmitFP8NeonFMLACall`

**BPF section:**  
`CodeGenFunction::EmitBPFBuiltinExpr` handles these BPF builtins:

- `__builtin_preserve_field_info`
- `__builtin_btf_type_id`
- `__builtin_preserve_type_info`
- `__builtin_preserve_enum_value`

It requires debug info for most operations and emits diagnostics when used without `-g`. It attaches `LLVMContext::MD_preserve_access_index` metadata for type/enum preservation and uses a static `BuiltinSeqNum` to prevent CSE where calls differ only by debug metadata.

**Utility and feature helpers:**

- `BuildVector(ArrayRef<llvm::Value *>)`
  - Requires power-of-two vector length.
  - Produces `ConstantVector` when all operands are constants.
  - Otherwise builds a `FixedVectorType` through repeated `insertelement` starting from poison.
- `EmitAArch64CpuInit()`
  - Emits a call to runtime function `__init_cpu_features_resolver`.
  - Marks callee DSO-local and default DLL storage.
- `EmitAArch64CpuSupports(const CallExpr *)`
  - Parses a string literal of `+`-separated features.
  - Validates features with `llvm::AArch64::parseFMVExtension`.
  - Ignores `"default"`.
- `EmitAArch64CpuSupports(ArrayRef<StringRef>)`
  - Computes a feature mask with `llvm::AArch64::getCpuSupportsMask`.
  - Reads runtime global `__aarch64_cpu_features`.
  - Tests whether all requested feature bits are present.

**Dependencies and integration role:**

- Depends heavily on LLVM IR construction APIs through `Builder`, `CGM`, `Intrinsic`, `Function`, `Value`, `FixedVectorType`, `ConstantInt`, and metadata APIs.
- Integrates Clang builtin semantic IDs with LLVM target intrinsics, making this a key ABI/codegen boundary for ARM/AArch64 builtin behavior.
- Depends on AArch64 runtime support globals/functions for CPU feature detection.
- BPF handling integrates Clang AST/debug info with LLVM BPF preservation intrinsics and metadata.

**Risks and edge cases:**

- Intrinsic signature construction is fragile: wrong `Ty`/`VTy`/lane type selection would produce verifier failures or wrong code.
- Many cases mutate `Ops` in-place with bitcasts, rotations, truncations, or lane extraction; case ordering and operand indexing are easy bug sources.
- FP constrained mode must stay consistent across all relevant floating-point operations.
- There is visible unreachable/dead code after `return EmitNeonCall(...)` in the `vminnmv_f16` case: `return Builder.CreateTrunc(Ops[0], HalfTy);`.
- BPF enum preservation assumes a specific AST shape using unchecked `cast<>` chains.
- `BuiltinSeqNum` is a static counter, so behavior is intentionally stateful during codegen to avoid CSE.

**Study notes:**

- Read this as a lowering table: each builtin family maps either to an LLVM intrinsic, a direct IR instruction sequence, or a memory operation.
- Pay close attention to type normalization before calls: many builtins bitcast operands to expected NEON vector/scalar shapes.
- For ARM NEON correctness, lane index extension, signedness selection, and vector width selection are the main recurring concerns.
- For BPF, the key concept is preserving source-level type/field/enum identity in IR metadata for later BTF-aware tooling.
