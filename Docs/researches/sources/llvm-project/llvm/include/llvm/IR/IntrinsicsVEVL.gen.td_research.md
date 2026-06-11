# Research: sources/llvm-project/llvm/include/llvm/IR/IntrinsicsVEVL.gen.td

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/llvm-project/llvm/include/llvm/IR/IntrinsicsVEVL.gen.td`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/llvm-project/llvm/include/llvm/IR/IntrinsicsVEVL.gen.td/chunk-71dfff81ba38-00001-of-00002_research.md` |
| 2 | 262144-265388 | `Docs/researches/chunks/sources/llvm-project/llvm/include/llvm/IR/IntrinsicsVEVL.gen.td/chunk-71dfff81ba38-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-71dfff81ba38-00001-of-00002`

## `sources/llvm-project/llvm/include/llvm/IR/IntrinsicsVEVL.gen.td`

This chunk is a generated-looking LLVM TableGen intrinsic declaration file for the VE target’s vector-length (`vl`) builtin surface. Every visible declaration is scoped with `let TargetPrefix = "ve"` and maps a Clang builtin name like `__builtin_ve_vl_vaddul_vvvl` to an LLVM intrinsic symbol like `int_ve_vl_vaddul_vvvl`.

Important configuration and symbols:
- Uses `ClangBuiltin<"...">` to expose target-specific C/C++ builtin entry points.
- Uses `Intrinsic` and `DefaultAttrsIntrinsic` to define return types, operand types, and memory effects.
- Common vector payload type is `LLVMType<v256f64>`, even for many integer/logical operations, reflecting the VE vector register ABI representation in this table.
- Mask types are `LLVMType<v256i1>` and `LLVMType<v512i1>`, with lowercase/uppercase suffixes in builtin names (`m` vs `M`) distinguishing mask widths.
- Scalar operands include `i64`, `i32`, `f64`, `f32`, plus `llvm_ptr_ty` for memory operations.
- The last `i32` operand is consistently present on VL forms and appears to be the vector length operand.

Visible intrinsic families include:
- Vector loads: `vld*`, `vldnc*`, `vldu*`, `vldlsx*`, `vldlzx*`, `vld2d*`, with read-memory effects and optional passthrough vector forms.
- Stores and scatters: `vst*`, `vsc*`, `vscl*`, with `IntrWriteMem`, including masked variants.
- Gather-style reads: `vgt*`, `vgtnc*`, `vgtu*`, `vgtl*sx/zx*`, marked `IntrReadMem`.
- Prefetch: `pfchv*`, marked `IntrInaccessibleMemOrArgMemOnly`.
- Register/lane/mask utilities: `lsv`, `lvs*`, `lvm`, `svm`, `vmrg`, `vmrgw`, `vshf`, `vcp`, `vex`.
- Arithmetic/logical/vector ops: add/sub/mul/div/compare/min/max, bitwise `vand/vor/vxor/veqv`, shifts, population/count/bit-reversal, conversions, reductions, floating arithmetic and FMA families.
- Floating mask creation/comparison families: many `vfmk*` and `pvfmk*` variants for comparison predicates, NaN/number tests, and packed lower/upper mask forms.

Integration role: this file is part of LLVM IR intrinsic definition data. TableGen consumes these declarations to generate intrinsic IDs, overload/type metadata, builtin mappings, and memory-effect metadata used by Clang lowering, IR verification, optimization, and VE backend instruction selection.

Risks:
- The signatures are ABI-sensitive: operand ordering, mask width, scalar width, and passthrough vector placement must match Clang builtin headers and backend lowering patterns.
- Memory attributes are semantically important. Mislabeling a load/store/gather/scatter as `IntrNoMem` or using weak memory effects could let optimizers reorder code incorrectly.
- The suffix grammar is dense (`vvvl`, `vsvmvl`, `vvvMvl`, etc.); copy/paste or generator errors can silently create wrong builtin signatures.
- Because this is a partial chunk, later declarations are unavailable; no conclusion should be drawn about file completeness.

Study notes:
- Read suffixes as compact type encodings: `v` vector, `s` scalar, `m/M` mask, `l` vector length, with variants adding passthrough vectors or masks.
- Compare each intrinsic family by pattern rather than line by line; most forms differ only by scalar type, mask width, passthrough operand, or memory effect.
- For backend work, trace one builtin through Clang builtin emission, LLVM intrinsic ID generation, and VE instruction selection to validate the expected signature.

### Chunk 2: `chunk-71dfff81ba38-00002-of-00002`

## `sources/llvm-project/llvm/include/llvm/IR/IntrinsicsVEVL.gen.td`

Purpose: this TableGen chunk defines LLVM VE target intrinsics and their Clang builtin names for vector-mask operations, control-register access, fences, and related side-effecting VE operations.

Important symbols/configuration:
- `let TargetPrefix = "ve"` scopes every intrinsic to the VE target intrinsic namespace.
- Mask logical intrinsics:
  - `int_ve_vl_xorm_mmm`, `int_ve_vl_eqvm_mmm`, `int_ve_vl_nndm_mmm`, `int_ve_vl_negm_mm`
  - `MMM` variants use `v512i1`; lowercase `mmm/mm` variants use `v256i1`.
- Mask-to-scalar intrinsics:
  - `int_ve_vl_pcvm_sml`, `int_ve_vl_lzvm_sml`, `int_ve_vl_tovm_sml`
  - Return `i64`, take a `v256i1` mask plus `i32`.
- Control-register/system intrinsics:
  - `int_ve_vl_lcr_sss` returns `i64`, no side effects marked.
  - `int_ve_vl_scr_sss`, `int_ve_vl_tscr_ssss`, `int_ve_vl_fidcr_sss` are marked `IntrHasSideEffects`.
- Fence/system-ordering intrinsics:
  - `int_ve_vl_fencei`, `int_ve_vl_fencem_s`, `int_ve_vl_fencec_s`, `int_ve_vl_svob`
  - All are void-returning and side-effecting.

Dependencies:
- Relies on LLVM TableGen intrinsic constructs: `ClangBuiltin`, `Intrinsic`, `LLVMType`, and intrinsic property flags.
- Uses VE-specific vector predicate types `v256i1` and `v512i1`, plus scalar `i32`/`i64`.

Integration role:
- Connects Clang builtins such as `__builtin_ve_vl_xorm_mmm` to LLVM IR intrinsics like `llvm.ve.vl.xorm.mmm`.
- The type signatures here are ABI/codegen-relevant because frontend builtin lowering, intrinsic verification, and backend instruction selection must agree exactly.

Risks:
- The visible first line is truncated, so one preceding intrinsic definition is incomplete in this chunk.
- Incorrect `IntrNoMem`/`IntrHasSideEffects` flags would affect optimization legality. The fence and control-register writes are explicitly protected with side effects, while pure mask operations are not.
- `mmm` versus `MMM` naming encodes different mask widths; mixing `v256i1` and `v512i1` signatures would create frontend/backend mismatches.

Study notes:
- The suffix convention is significant: lowercase mask forms operate on `v256i1`, uppercase forms on `v512i1`.
- `Intrinsic<[], ...>` denotes void-returning intrinsics.
- `IntrNoMem` does not mean “no observable effect” when paired with `IntrHasSideEffects`; it only says memory is not read or written.
