# Research: sources/llvm-project/clang/include/clang/Basic/arm_sve.td

Source group: `group-004797-944c3e2fd9f5`
Grouped report: `Docs/researches/groups/group-004797-944c3e2fd9f5_research.md`

## `sources/llvm-project/clang/include/clang/Basic/arm_sve.td`
- Purpose: master TableGen source for Clang’s ARM SVE and SME builtin surface. It enumerates ACLE-style intrinsic definitions that the TableGen backend later turns into generated builtin declarations and LLVM intrinsic mappings.
- Important symbols/configuration:
  - Includes [`arm_sve_sme_incl.td`](sources/llvm-project/clang/include/clang/Basic/arm_sve_sme_incl.td), then builds almost everything from `MInst`, `SInst`, `Inst`, `let SVETargetGuard = ...`, and `let SMETargetGuard = ...`.
  - Large families are factored through multiclasses such as `svdup_base`, `SInstZPZ`, `SInstZPZZ`, `SInstZPZZZ`, `SInst_SHIFT`, `SVEPerm`, `SInstCvtMXZ`, `MultiVecLoad`, and `MultiVecStore`.
  - Flags drive semantics more than the names do: `VerifyRuntimeMode`, `IsLoad`/`IsStore`, gather/scatter flags, overload-selection flags, `IsByteIndexed`, `ReverseCompare`, `IsReductionQV`, `IsStreaming`, etc.
  - Feature gating is explicit and dense: `bf16`, `sve2`, `sve2p1`, `sve2p2`, `sve2p3`, `i8mm`, `f64mm`, `sve-aes`, `fp8`, `sme2`, `sme2p1`, `sme2p2`, `sme2p3`, and combinations like `"sve2p1|sme2p1"`.
  - Immediate constraints are encoded locally with `ImmCheck<...>`; lane, shift, extract, rotation, and count-range validation are part of the builtin definition, not a later pass.
- Dependencies:
  - Directly depends on the shared schema in `arm_sve_sme_incl.td`.
  - Uses intrinsic names such as `aarch64_sve_ld1`, `aarch64_sve_add`, `aarch64_sve_fcvtzs`, etc., so it is coupled to LLVM intrinsic naming and to the emitter/backend that interprets prototype/type strings.
  - Some entries explicitly rely on external custom handling, e.g. comments noting macro/custom expansion by `SveEmitter.cpp`.
- Integration role:
  - Central registry for ARM vector builtins across plain SVE, newer SVE2.x revisions, optional crypto/fp8 extensions, and SME/streaming-mode variants.
  - Encodes both frontend API shape and enough metadata for codegen lowering decisions: overload resolution, merge policy suffixes, memory element types, runtime-mode verification, and feature availability.
- Risks:
  - Extremely high typo surface: prototype strings, type strings, intrinsic names, and target guards are all compact string encodings.
  - Repetition across signed/unsigned, scalar/vector, vnum, gather/scatter, x2/x4, and SVE/SME variants makes drift easy.
  - Duplicate spellings under different guards are intentional but hard to audit.
  - Definitions with empty intrinsic names or custom comments indicate special lowering paths that are easy to break if the emitter logic changes.
- Study notes:
  - Read this file as a declarative matrix, not as algorithms.
  - Start by understanding one family end-to-end, such as `SVLD1`, `SVLD1_VNUM`, gather/scatter variants, and then compare with `SVST1`.
  - Keep the shared prototype/type legend from `arm_sve_sme_incl.td` beside this file; without it, strings like `"dPcx"` or `"csilUcUsUiUlhfdbm"` are opaque.
  - The tail of the file shifts from baseline SVE into SVE2+/SME multivector and streaming intrinsics; those sections reuse the same schema but with different guards and tuple/multivector encodings.
