# Research: sources/gcc/libgrust/rustc-lib/stdarch/crates/core_arch/src/mips/msa.rs

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_42ea10ca768d_0001: lines 1-7036
- chunk_d10b82ed4654_0002: lines 7037-16161
- chunk_eca0e7cf06b3_0003: lines 16162-18448

## Synthesized Findings

### chunk_42ea10ca768d_0001 lines 1-7036

# Chunk Research: chunk_42ea10ca768d_0001

Source path: `sources/gcc/libgrust/rustc-lib/stdarch/crates/core_arch/src/mips/msa.rs`  
Line range: 1-7036

## Scope and Role

This chunk is the opening portion of the Rust `core_arch` MIPS SIMD Architecture module. It defines the public vector lane types, imports the MSA immediate-constification macro module, declares a large `extern "C"` surface mapped to LLVM `llvm.mips.*` intrinsics, and implements public Rust wrappers from `__msa_add_a_b` through `__msa_msubr_q_w`.

The module is included by `src/mips/mod.rs` only when `target_feature = "fp64"` is enabled, then re-exported as part of `core_arch::mips::*`. Every public wrapper in this chunk is `unsafe`, `#[inline]`, and `#[target_feature(enable = "msa")]`, so callers must satisfy MSA CPU-feature and intrinsic preconditions.

## Public Types

Lines 16-67 use the crate-level `types!` macro to define 128-bit MIPS vector types:

- Signed integer vectors: `v16i8`, `v8i16`, `v4i32`, `v2i64`.
- Unsigned integer vectors: `v16u8`, `v8u16`, `v4u32`, `v2u64`.
- Floating vectors: `v4f32`, `v2f64`.

These types are the API boundary for nearly every wrapper in the chunk. The implementations frequently pass them directly to LLVM intrinsics or use `crate::mem::transmute` to reinterpret an operand as the ABI type expected by a specific LLVM intrinsic.

## Extern Intrinsic Surface

Lines 70-1140 declare `extern "C"` functions with `#[link_name = "llvm.mips..."]`. These are not user-facing APIs but are the direct backend dependency for the wrappers. The declarations cover the complete MSA intrinsic set for the whole source file, not only the wrappers present in this chunk. As a result, many extern declarations in this chunk are consumed by later chunks.

Extern groups visible here include:

- Integer arithmetic and saturation: add, subtract, average, absolute sum, multiply-add/subtract, max/min, divide, modulo.
- Bit operations: logical `and/or/nor/xor`, immediate logical ops, bit clear/set/negate/insert/select, branch-test masks.
- Comparisons: integer signed/unsigned comparisons, immediate comparisons, and floating-point quiet/signaling/unordered comparisons.
- Control register access: `cfcmsa` and `ctcmsa`.
- Floating point: add, subtract, multiply, divide, sqrt, reciprocal, reciprocal sqrt, min/max, class, conversion, rounding/truncation, fixed-point conversion, and exponent scaling.
- Data movement: interleave, pack, splat, insert, copy, load/store, shuffle, shift, population count, leading sign/zero count.

The extern block is marked `#[allow(improper_ctypes)]` because Rust vector wrapper types are passed over an FFI-like boundary to compiler intrinsics.

## Public Wrapper APIs in This Chunk

The public functions implemented in lines 1143-7036 are thin wrappers around the extern declarations. They generally preserve the MSA instruction naming convention as Rust names prefixed with `__msa_`.

The implemented API families in this chunk are:

- `add_a`, `adds_a`, `adds_s`, `adds_u`, `addv`, `addvi`: absolute, saturated, vector, and immediate addition.
- `and_v`, `andi_b`: vector and immediate bitwise AND.
- `asub_s`, `asub_u`: absolute difference.
- `ave_s`, `ave_u`, `aver_s`, `aver_u`: signed/unsigned average and rounded average.
- `bclr`, `bclri`, `bset`, `bseti`, `bneg`, `bnegi`: bit clear/set/negate by vector or immediate bit index.
- `binsl`, `binsli`, `binsr`, `binsri`: bit insert left/right by vector or immediate index.
- `bmnz`, `bmnzi`, `bmz`, `bmzi`, `bsel`, `bseli`: bit mask merge/select operations.
- `bnz_*`, `bz_*`: branch-test style predicates returning `i32` masks or condition values.
- `ceq`, `ceqi`, `cle_s/u`, `clei_s/u`, `clt_s/u`, `clti_s/u`: vector and immediate compare operations. Unsigned compare wrappers intentionally return signed mask vectors such as `v16i8`, `v8i16`, `v4i32`, and `v2i64`.
- `cfcmsa`, `ctcmsa`: copy from/to MSA control registers.
- `copy_s`, `copy_u`: copy selected vector elements into a general-purpose scalar result with sign or zero extension.
- `div_s`, `div_u`, `mod_s`, `mod_u`: vector integer division and modulo.
- `dotp_s/u`, `dpadd_s/u`, `dpsub_s/u`: dot-product, dot-product add, and dot-product subtract.
- Floating-point operations from `fadd` through `ftrunc_u`: arithmetic, comparisons, classification, conversion, fixed-point conversion, min/max, reciprocal/sqrt, rounding, truncation, and unordered/signaling predicates.
- `hadd_s/u`, `hsub_s/u`: horizontal add/subtract widening operations.
- `ilvev`, `ilvl`, `ilvod`, `ilvr`: interleave even/left/odd/right element groups.
- `insert`, `insve`: insert scalar or vector-selected element into a vector.
- `ld_*`, `ldi_*`: vector load and immediate load.
- `madd_q`, `maddr_q`, `maddv`: fixed-point and integer multiply-add variants.
- `max_a`, `max_s/u`, `maxi_s/u`, `min_a`, `min_s/u`, `mini_s/u`: absolute, signed, unsigned, and immediate max/min.
- `move_v`: vector move.
- `msub_q`, `msubr_q`: fixed-point multiply-subtract and rounded multiply-subtract. The chunk ends immediately after `__msa_msubr_q_w`; subsequent multiply-subtract vector wrappers continue in the next chunk.

## Control Flow and Implementation Pattern

There is almost no algorithmic control flow in this chunk. Each wrapper maps one Rust API call to one LLVM intrinsic call:

1. The wrapper takes vector, scalar, pointer, or immediate operands.
2. If the target MSA instruction requires an immediate operand, the wrapper declares a tiny local `macro_rules! call` adapter.
3. The wrapper dispatches through one of the `constify_*` macros imported from `mips/msa/macros.rs`.
4. Otherwise, it directly calls the corresponding `msa_*` extern function.
5. Many second operands are passed as `mem::transmute(...)` before the extern call. This is used to satisfy LLVM intrinsic ABI typing while exposing a more natural Rust type at the public wrapper boundary.

The immediate wrappers use `#[rustc_args_required_const(N)]`, where `N` is the zero-based argument index that must be a compile-time constant. Examples in this chunk include `addvi_*`, `bclri_*`, `ceqi_*`, `copy_*`, `ld_*`, `ldi_*`, `maxi_*`, and `mini_*`.

The immediate constification macros are external to this source file but visible as a dependency at `src/mips/msa/macros.rs`. Those macros expand a masked immediate value into a match arm that invokes the local `call` macro with a literal immediate. The macro families used by this chunk include `constify_imm_s13`, `constify_imm_s12`, `constify_imm_s11`, `constify_imm_s10`, `constify_imm6`, `constify_imm5`, `constify_imm_s5`, `constify_imm4`, `constify_imm3`, `constify_imm2`, and `constify_imm1`.

## State and Side Effects

Most wrappers are pure register-to-register intrinsic calls from Rust's perspective, but several have externally observable effects or architecture-state coupling:

- `__msa_cfcmsa` reads an MSA control register selected by an immediate.
- `__msa_ctcmsa` writes an MSA control register selected by an immediate.
- `__msa_ld_b`, `__msa_ld_h`, `__msa_ld_w`, and `__msa_ld_d` read memory from a raw `*mut u8` base plus an immediate offset.
- Division and modulo wrappers document MSA-level unpredictable results when divisor elements are zero.
- Floating-point wrappers depend on the target's MSA floating-point behavior, including NaN, unordered, quiet/signaling comparison, rounding, and exception semantics.

No Rust-owned mutable module state is defined in this chunk.

## Dependencies

Internal dependencies:

- `crate::mem` for `mem::transmute` in many wrappers.
- `types!` macro from the surrounding `core_arch` infrastructure.
- `mips/msa/macros.rs` for immediate constification macro expansion.
- `stdarch_test::assert_instr` under `#[cfg(test)]` for instruction selection tests.

Compiler/backend dependencies:

- LLVM MIPS intrinsic symbols such as `llvm.mips.add.a.b`, `llvm.mips.fadd.w`, `llvm.mips.ld.d`, and many others.
- Rust `#[target_feature(enable = "msa")]` code generation.
- Rust internal `#[rustc_args_required_const]` attributes for immediate operands.

Architecture/configuration dependency:

- The parent MIPS module compiles and re-exports this MSA module only under `#[cfg(target_feature = "fp64")]`, with a comment noting that non-`fp64` builds fail in LLVM even if unused.

## Risks and Edge Cases

- The wrappers are `unsafe` and assume the caller runs them only when MSA is available. Calling across an unsupported CPU or compilation target can be undefined or fail to codegen.
- Raw memory loads use `*mut u8` and immediate offsets; alignment, address validity, and architectural load semantics are caller responsibilities.
- `mem::transmute` is used extensively for same-width vector reinterpretation. This is compact but brittle if vector type layout, lane type, or extern signatures drift.
- Immediate macros mask inputs before dispatch. This matches common intrinsic lowering constraints but can silently wrap an out-of-range immediate rather than rejecting it at runtime; the API relies on compile-time constant requirements and architecture semantics.
- The `constify_imm_s13` macro in the dependency file has an apparent anomalous arm around the positive offset sequence (`3700 => $expand!(3700)`) amid otherwise 8-byte-aligned offsets. This chunk uses that macro for `ld.d`, so the merged file review should verify whether this is intentional, unreachable due to masking/alignment, or a typo.
- Some `cfg_attr(test, assert_instr(...))` metadata appears inconsistent with function parameter names in visible wrappers, for example `sat_*` assertions are in later code but externs are in this chunk; cross-chunk validation should confirm instruction-test metadata for all immediate widths.
- Several 16-bit floating-point intrinsics are present only as commented-out `FIXME` sections. The wrappers that would use `f16x8` are block-commented in this chunk, and the extern declarations for those symbols are also commented. Any merged report should avoid treating `f16x8` as an active public type in this file.
- Control-register wrappers are documented as not testable in user mode. Their `assert_instr` attributes may compile-check instruction selection, but behavior validation requires privileged or architecture-specific handling.
- Division and modulo operations explicitly document unpredictable results on zero divisors; callers must guard inputs if deterministic behavior matters.

## Unresolved Cross-Chunk References

- The extern block declares many functions whose wrappers occur after line 7036, including `msubv`, `mul_q`, `mulr_q`, `mulv`, `nloc`, `nlzc`, logical `nor/or`, packing, population count, saturation, shifts, splats, stores, subtraction, shuffle, and XOR families.
- This chunk ends after `__msa_msubr_q_w`; the next wrapper group beginning with vector multiply-subtract is outside the requested range.
- Test coverage for this module starts much later in the file, outside this chunk. The active wrappers here include `#[cfg_attr(test, assert_instr(...))]`, but the actual test module and test vectors are cross-chunk references.
- The detailed definitions of the `types!` macro are outside this file. The merged report should connect these MSA vector newtypes to the shared `core_arch` SIMD type generation machinery.
- The parent module gating in `src/mips/mod.rs` is outside this source file but directly controls whether this module is available to users.


### chunk_d10b82ed4654_0002 lines 7037-16161

# Chunk Research: chunk_d10b82ed4654_0002

Source: `sources/gcc/libgrust/rustc-lib/stdarch/crates/core_arch/src/mips/msa.rs`  
Line range: 7037-16161

## Scope

This chunk covers the tail of the public MIPS MSA intrinsic wrapper definitions, from `__msa_msubv_b` through `__msa_xori_b`, then enters the file's `#[cfg(test)] mod tests` block and covers tests from `test_msa_add_a_b` through the beginning of `test_msa_mul_q_w`. It is a partial view of the file: many wrappers tested here are defined in earlier chunks, while many wrappers defined in this chunk are tested after line 16161.

## APIs And Exports

The exported items in this range are `#[inline]`, `#[target_feature(enable = "msa")]`, `pub unsafe fn` wrappers over lower-level MSA intrinsic functions. Most have `#[cfg_attr(test, assert_instr(...))]` to validate the expected instruction mnemonic during tests. The wrapper names follow the public `__msa_*` convention and preserve MSA suffixes for lane width or instruction form.

The arithmetic and fixed-point multiply family starts at the chunk boundary with:

- `__msa_msubv_{b,h,w,d}`: vector multiply-and-subtract for signed integer lanes, discarding the most significant half of each multiplication result.
- `__msa_mul_q_{h,w}` and `__msa_mulr_q_{h,w}`: fixed-point multiply with non-rounded and rounded forms.
- `__msa_mulv_{b,h,w,d}`: vector integer multiply.

Bit-count and logical wrappers include:

- `__msa_nloc_{b,h,w,d}` and `__msa_nlzc_{b,h,w,d}` for leading one/zero counts.
- `__msa_nor_v`, `__msa_or_v`, and `__msa_xor_v` operating on `v16u8`.
- Immediate byte logical wrappers `__msa_nori_b`, `__msa_ori_b`, and `__msa_xori_b`, each requiring a constant 8-bit immediate.

Packing, population count, and saturation wrappers include:

- `__msa_pckev_{b,h,w,d}` and `__msa_pckod_{b,h,w,d}` for even/odd lane packing.
- `__msa_pcnt_{b,h,w,d}` for per-lane population count.
- `__msa_sat_s_{b,h,w,d}` and `__msa_sat_u_{b,h,w,d}` for signed and unsigned immediate saturation with lane-width-specific immediate sizes.

Shuffle, slide, splat, and shift wrappers include:

- `__msa_shf_{b,h,w}` for immediate set shuffles. No `__msa_shf_d` appears in this chunk.
- `__msa_sld_{b,h,w,d}` for GPR-controlled column slides, plus `__msa_sldi_{b,h,w,d}` for immediate slides.
- `__msa_sll_{b,h,w,d}` and `__msa_slli_{b,h,w,d}` for left shifts.
- `__msa_splat_{b,h,w,d}` for GPR-selected lane splats, plus `__msa_splati_{b,h,w,d}` for immediate lane splats.
- `__msa_sra`, `__msa_srar`, `__msa_srl`, and `__msa_srlr` families, each with vector and immediate forms across byte, halfword, word, and doubleword lanes.

Memory and subtract wrappers include:

- `__msa_st_{b,h,w,d}` storing vector contents through a raw `*mut u8` base pointer plus a constant signed immediate offset.
- `__msa_subs_s_{b,h,w,d}` and `__msa_subs_u_{b,h,w,d}` for signed and unsigned saturated subtract.
- `__msa_subsus_u_{b,h,w,d}` for signed-from-unsigned subtraction with unsigned saturation.
- `__msa_subsuu_s_{b,h,w,d}` for unsigned subtraction with signed saturation.
- `__msa_subv_{b,h,w,d}` and `__msa_subvi_{b,h,w,d}` for normal vector and immediate subtract.

The chunk ends the public wrapper section with:

- `__msa_vshf_{b,h,w,d}` for vector data-preserving shuffle.
- `__msa_xor_v` and `__msa_xori_b`.

The test module begins at line 9235. It imports `crate::core_arch::{mips::msa::*, simd::*}`, `crate::mem`, `std::{f32, f64}`, and `stdarch_test::simd_test`. Tests covered here validate a broad prefix of the file's MSA API surface, including add, saturated add, bit operations, comparisons, copy/extract, division/modulo, dot products, floating-point arithmetic and predicates, interleaving, insertion, loads/immediates, min/max, and multiply-subtract/multiply forms through `mul_q_w`.

## Control Flow

The wrapper control flow is intentionally flat. Non-immediate wrappers perform one intrinsic call and return the result. Many binary or ternary wrappers convert one operand with `mem::transmute` to match the lower-level intrinsic signature, for example passing a typed vector argument as the representation expected by `msa_*`.

Immediate wrappers all follow the same compile-time dispatch pattern:

1. `#[rustc_args_required_const(N)]` marks the immediate argument position as requiring a constant.
2. A local `macro_rules! call` captures the non-immediate operands.
3. The wrapper invokes a lane-width-specific `constify_imm*` macro, such as `constify_imm8!`, `constify_imm5!`, `constify_imm1!`, or signed-offset forms like `constify_imm_s10!`.
4. The selected macro expansion calls the matching lower-level `msa_*` intrinsic with a literal immediate.

This range has no loops, branches, allocation, or shared mutable state in production wrappers. The only stateful side effect is in `__msa_st_{b,h,w,d}`, which writes vector data to the caller-provided memory address plus the immediate offset.

Test control flow is also repetitive. Each `#[simd_test(enable = "msa")]` function constructs SIMD vectors, computes an expected vector or scalar result, invokes the public `__msa_*` wrapper inside an unsafe test, transmutes between public wrapper vector types and test SIMD helper types, and asserts equality. Some tests are commented out rather than conditionally skipped where compiler/backend behavior or missing support is known.

## State And Safety

The wrappers are all `unsafe` because they expose target-specific MSA instructions and depend on `#[target_feature(enable = "msa")]`. Callers must ensure execution on hardware/runtime contexts where MSA is available, or call them only through appropriate target-feature dispatch.

State is not stored between calls. All vector wrappers are value-in/value-out except stores. The store wrappers accept raw `*mut u8`; pointer validity, alignment if required by the backend/instruction, object bounds for the 16-byte vector store, and offset correctness are the caller's responsibility.

`mem::transmute` is central to the implementation and tests. It assumes same-size and compatible vector representations across signed/unsigned or intrinsic/test vector types. This is common in `core_arch`, but it means type layout and ABI changes outside this chunk can break correctness without changing local control flow.

Immediate arguments are protected by both rustc const-argument attributes and `constify_*` macros. The macro families are not defined in this chunk, so range enforcement and diagnostics for invalid immediates are cross-chunk dependencies.

The tests depend on exact vector equality. For floating-point operations this can be fragile for reciprocal, reciprocal-square-root, division, and conversion results if backend codegen, target flags, or hardware rounding behavior differ. The tests also include NaN predicate cases and expect integer masks such as `-1`/`0`.

## Dependencies

Local dependencies visible from this chunk:

- Public vector aliases such as `v16i8`, `v8i16`, `v4i32`, `v2i64`, unsigned variants, and float-related vectors are defined earlier in the file or module tree.
- Lower-level intrinsic functions named `msa_*` are required for every wrapper and are defined outside this visible slice, likely as platform intrinsics or private wrappers earlier in the same module.
- `mem::transmute` is used in both wrappers and tests.
- `constify_imm1!`, `constify_imm2!`, `constify_imm3!`, `constify_imm4!`, `constify_imm5!`, `constify_imm6!`, `constify_imm8!`, and signed offset macros `constify_imm_s10!` through `constify_imm_s13!` are referenced but not defined here.
- `#[rustc_args_required_const]`, `#[target_feature(enable = "msa")]`, and `#[cfg_attr(test, assert_instr(...))]` rely on compiler/stdarch infrastructure outside this chunk.
- The test module depends on `stdarch_test::simd_test`, `crate::core_arch::simd::*` lane constructors such as `i8x16::new`, `u32x4::new`, `f32x4::new`, and the public MSA wrappers imported with `mips::msa::*`.

## Test Coverage Visible In This Chunk

The visible tests validate a large prefix of the MSA API, not just the wrappers defined in this chunk. This matters for chunk merging: the test module begins here and its order restarts from `test_msa_add_a_b`, covering APIs from earlier chunks before reaching functions exported in this chunk.

Covered categories include:

- Integer arithmetic: add, saturated add, absolute subtract, average, rounded average, subtract variants, divide, modulo, dot product, horizontal add/subtract, min/max, and multiply-add/subtract.
- Bit and logical operations: and, immediate and, bit clear/set/negate/insert/select, branch-condition-style zero/nonzero tests, logical masks, and move.
- Comparisons and copies: signed/unsigned comparisons, immediate comparisons, copy/extract signed and unsigned lanes.
- Floating-point operations: arithmetic, comparisons including ordered/unordered and NaN cases, class, conversion between integer/floating/fixed-point forms, reciprocal, reciprocal square root, sqrt, log2, exp2 scaling, truncation, rounding, min/max absolute variants, and fused multiply-add/subtract.
- Lane movement and memory: fill, interleave families, insert/insve, loads, and immediate load.
- Chunk-ending tests reach `test_msa_msubv_{b,h,w,d}`, `test_msa_mul_q_h`, and begin `test_msa_mul_q_w`.

Commented-out tests identify unresolved or unsupported cases: `ceqi_d`, `cfcmsa`, `clei_s_d`, `clti_s_d`, `ctcmsa`, 16-bit float extraction tests, `ldi_d` due to a noted LLVM sign issue, and several immediate min/max signed 64-bit cases. These comments are significant test-gap and backend-risk signals.

## Risks

Immediate argument metadata must remain synchronized across three places: the public parameter name/documentation, `#[rustc_args_required_const]` index, and the `constify_imm*` macro width. A wrong width or index would produce bad codegen or allow invalid immediates. The chunk shows many such wrappers, increasing copy/paste risk.

Some `assert_instr` attributes appear to use immediate field names that differ from wrapper parameter names, for example saturation wrappers using attributes such as `imm4 = 0b111` for byte saturation or `imm2 = 0b11111` for word saturation. This may be an `assert_instr` convention, but it is a review point because the wrapper itself uses `imm3`, `imm5`, or `imm6` and the constify macro matching those names.

The documentation comments contain copy/paste defects visible in this chunk, such as malformed text around shuffle element ranges, repeated `imm6` wording for smaller logical rounded shifts, and a `6432it` typo in `subsus_u.w`. These do not affect generated code but can mislead users of unstable architecture intrinsics.

The store wrappers expose raw memory writes with signed immediate offsets. Tests for loads are visible in this chunk, but store tests are not visible before line 16161. Store behavior and safety coverage may be in a later chunk or absent.

Many tests use exact floating-point constants for operations that may vary by backend precision, rounding mode, or target behavior. The comments around SIGFPE behavior and disabled 16-bit float cases show known gaps.

The chunk boundary cuts through `test_msa_mul_q_w`; its assertion and expected result are not fully visible here. Any per-file synthesis must merge the following chunk to avoid treating the test as incomplete source-level evidence.

## Unresolved Cross-Chunk References

Definitions before this chunk are needed for vector type aliases, imports, lower-level `msa_*` functions, `constify_*` macros, and the many public wrappers tested between lines 9235 and 14894.

The public wrappers defined in this chunk from `__msa_msubv_*` onward mostly have their tests later in this chunk or later chunks. In particular, tests for wrappers after `__msa_mul_q_w` are outside the visible range.

The `#[cfg(test)] mod tests` block starts in this chunk but does not end here. Later chunks are required to capture the rest of the test module, including the completion of `test_msa_mul_q_w` and tests for subsequent wrapper families.

The lower-level intrinsic declarations and target-specific codegen mapping are outside the visible range. This chunk can confirm wrapper-to-intrinsic naming and argument forwarding patterns, but not intrinsic implementation correctness.

The commented FIXME items reference backend limitations and missing features that require context from earlier or later source, compiler issue history, or target test infrastructure to decide whether they are still current.


### chunk_eca0e7cf06b3_0003 lines 16162-18448

# Chunk Research: chunk_eca0e7cf06b3_0003

Source: `sources/gcc/libgrust/rustc-lib/stdarch/crates/core_arch/src/mips/msa.rs`  
Line range: 16162-18448

## Scope

This chunk is the final part of the `#[cfg(test)] mod tests` module for the MIPS MSA Rust intrinsic wrapper file. It does not define new public APIs; it exercises public `__msa_*` wrappers already defined earlier in the file. The range begins in the middle of `test_msa_mul_q_w` at the expected-result/assertion tail, then contains full test functions from `test_msa_mulr_q_h` through `test_msa_xori_b`, and ends by closing the test module at line 18448.

The tests are all `unsafe fn` cases annotated with `#[simd_test(enable = "msa")]`. Each one builds fixed SIMD vectors, transmutes them into the wrapper ABI vector types, invokes one MSA wrapper, transmutes the result back into portable test vector types, and compares against a literal expected value with `assert_eq!`. The only tests in this chunk with persistent side effects are the store tests, which write into local stack arrays through `*mut u8` pointers and compare the mutated arrays.

## APIs And Test Entry Points

The executable entry points visible in this chunk are test functions generated/registered by `stdarch_test::simd_test`:

- Partial in-range tail: `test_msa_mul_q_w`, validating `__msa_mul_q_w`.
- Fixed-point multiply tests: `test_msa_mulr_q_h`, `test_msa_mulr_q_w`, `test_msa_mulv_b`, `test_msa_mulv_h`, `test_msa_mulv_w`, `test_msa_mulv_d`.
- leading-count/popcount tests: `test_msa_nloc_{b,h,w,d}`, `test_msa_nlzc_{b,h,w,d}`, and `test_msa_pcnt_{b,h,w,d}`.
- Bitwise tests: `test_msa_nor_v`, `test_msa_nori_b`, `test_msa_or_v`, `test_msa_ori_b`, `test_msa_xor_v`, and `test_msa_xori_b`.
- Pack/interleave-style tests in this range: `test_msa_pckev_{b,h,w,d}` and `test_msa_pckod_{b,h,w,d}`.
- Saturation tests: `test_msa_sat_s_{b,h,w,d}`, `test_msa_sat_u_{b,h,w,d}`, `test_msa_subs_s_{b,h,w,d}`, `test_msa_subs_u_{b,h,w,d}`, `test_msa_subsus_u_{b,h,w,d}`, and `test_msa_subsuu_s_{b,h,w,d}`.
- Shuffle/slide/splat tests: `test_msa_shf_{b,h,w}`, `test_msa_sld_{b,h,w,d}`, `test_msa_sldi_{b,h,w,d}`, `test_msa_splat_{b,h,w,d}`, `test_msa_splati_{b,h,w,d}`, and `test_msa_vshf_{b,h,w,d}`.
- Shift tests: `test_msa_sll_{b,h,w,d}`, `test_msa_slli_{b,h,w,d}`, `test_msa_sra_{b,h,w,d}`, `test_msa_srai_{b,h,w,d}`, `test_msa_srar_{b,h,w,d}`, `test_msa_srari_{b,h,w,d}`, `test_msa_srl_{b,h,w,d}`, `test_msa_srli_{b,h,w,d}`, `test_msa_srlr_{b,h,w,d}`, and `test_msa_srlri_{b,h,w,d}`.
- Store tests: `test_msa_st_b`, `test_msa_st_h`, `test_msa_st_w`, and `test_msa_st_d`.
- Subtract tests: `test_msa_subv_{b,h,w,d}` and `test_msa_subvi_{b,h,w,d}`.

The wrappers exercised by these tests are the public `__msa_*` functions with the same suffixes. Immediate-taking wrappers in this range include `__msa_nori_b`, `__msa_ori_b`, `__msa_sat_s_*`, `__msa_sat_u_*`, `__msa_shf_*`, `__msa_sldi_*`, `__msa_slli_*`, `__msa_splati_*`, `__msa_srai_*`, `__msa_srari_*`, `__msa_srli_*`, `__msa_srlri_*`, `__msa_st_*`, `__msa_subvi_*`, and `__msa_xori_b`.

## Control Flow

Each test follows a simple linear structure:

1. Construct one or more input vectors with concrete lane values using `i8x16::new`, `i16x8::new`, `i32x4::new`, `i64x2::new`, `u8x16::new`, `u16x8::new`, `u32x4::new`, or `u64x2::new`.
2. Construct an expected vector or expected array named `r`.
3. Convert portable SIMD test vectors to the MSA wrapper argument types with `mem::transmute`.
4. Call exactly one `__msa_*` wrapper, passing either vectors, immediates, GPR-like scalar counts, or raw memory pointers depending on the intrinsic.
5. Convert the wrapper result back with `mem::transmute` and compare with `assert_eq!`, or for stores, compare the mutated local array with the expected array.

There are no loops, branches, helper calls, or shared fixture state in this range. The `#[simd_test(enable = "msa")]` attribute is the main external control-flow hook: the stdarch test framework runs each function only in an MSA-enabled test context.

The data coverage is grouped by ISA behavior:

- Lines 16162-16289 validate fixed-point multiply variants and ordinary lane-wise multiplication. The range starts with the expected value for `__msa_mul_q_w`, then tests rounded fractional multiply and vector multiply across halfword, word, byte, and doubleword lane widths.
- Lines 16292-16448 validate leading one/zero counts, bitwise NOR/NORI, and unsigned immediate NOR behavior.
- Lines 16451-16648 validate OR/ORI and even/odd packing results for byte, halfword, word, and doubleword lanes.
- Lines 16651-16810 validate population count and signed/unsigned immediate saturation. The tests deliberately use signed minima/maxima and unsigned maxima to check clamp boundaries.
- Lines 16813-17003 validate immediate shuffle, GPR slide, and immediate slide behavior. The slide tests use sequential input vectors so lane movement is directly visible; `sld_h` and `sldi_h` both contain a commented-out `let c = 5 as i32`, while the actual call uses immediate/count `2`.
- Lines 17006-17237 validate left shifts and element splats. `splat_d` passes index `3` to a two-lane operation, relying on the wrapper/instruction semantics that GPR indices are interpreted modulo the lane count.
- Lines 17240-17776 validate arithmetic/logical right shifts and rounded variants. These tests use negative input lanes, signed extrema, and high shift counts to expose sign extension, logical zero-fill, modulo shift counts, and rounding behavior.
- Lines 17779-17835 validate stores by writing a vector into a stack array through `arr.as_mut_ptr() as *mut u8` at offset `0`.
- Lines 17839-18285 validate saturating and wrapping subtraction variants, including signed-signed, unsigned-unsigned, unsigned-minus-signed saturated-to-unsigned, unsigned-minus-unsigned saturated-to-signed, ordinary vector subtract, and immediate subtract.
- Lines 18288-18447 validate vector shuffle and XOR/XORI behavior.
- Line 18448 closes the test module opened earlier in the file.

## State And Data Flow

State is intentionally local to each test:

- Input state lives in immutable local vectors such as `a`, `b`, and sometimes `c`.
- Expected state lives in local `r` vectors or arrays.
- Conversion state is transient and flows through `mem::transmute` at every wrapper boundary. The portable test vector types are used for readable construction and comparison, while the wrapper APIs take the architecture-specific vector aliases.
- Immediate state is represented by literal `i32` constants such as `1`, `2`, `3`, `4`, `5`, `7`, `17`, `37`, `120`, `156`, and `216`. The immediate wrappers themselves require compile-time constants in their earlier definitions; these tests satisfy that by passing literals.
- Store tests allocate mutable arrays on the stack, pass their base address as `*mut u8`, and check that the wrapper writes the expected lane bytes/halfwords/words/doublewords at offset `0`.

There is no global mutable state, no allocation beyond stack locals, no file/network I/O, and no persisted test artifact. The only cross-test state is implicit: all tests depend on the imported names and public wrappers from the enclosing module imports.

## Dependencies

This chunk depends on imports and definitions outside the requested line range:

- The enclosing test module, opened earlier at line 9235, imports `crate::core_arch::{mips::msa::*, simd::*}` and `crate::mem`, plus `stdarch_test::simd_test`. Those imports provide all `__msa_*` wrappers, portable SIMD test vector constructors, `mem::transmute`, and the test attribute.
- Public wrapper definitions earlier in `msa.rs` provide the `__msa_*` functions. Those wrappers generally have `#[target_feature(enable = "msa")]`, forward to low-level compiler intrinsics such as `msa_*`, and for immediates use `constify_imm*` or `constify_imm_s*` macros to enforce valid constant immediates.
- The store wrappers earlier in the file require raw `*mut u8` memory bases and signed immediate offsets of different widths (`imm_s10` through `imm_s13`) depending on lane size.
- The Rust test environment must support MIPS MSA target features. These tests are not meaningful on a target/configuration where `#[simd_test(enable = "msa")]` cannot arrange MSA execution.
- Standard `assert_eq!` requires the SIMD vector test types and arrays to implement equality and debug formatting.

## Risks And Edge Cases

- The chunk starts mid-function. `test_msa_mul_q_w` is only partially visible here; its input vector setup is in the previous chunk, while this chunk contains its expected vector and assertion.
- The tests rely heavily on `unsafe` `mem::transmute` between portable SIMD test types and architecture vector aliases. This is conventional in stdarch tests, but any ABI/layout drift in those vector types would invalidate many tests at once.
- Immediate wrapper tests only cover one or a few representative constants. They do not exercise out-of-range immediates, every legal boundary, or the compile-fail behavior of non-constant immediates.
- Some GPR-index behavior is tested with modulo-sensitive values, notably `test_msa_splat_d` passing index `3` for a two-lane vector. This confirms one behavior point but also makes the expected result dependent on the exact MSA modulo semantics implemented by the wrapper.
- Several right-shift and rounded-right-shift tests compare results through signed vector types even for logical shift semantics. Negative-looking expected byte/word values may represent unsigned bit patterns after transmute, so changing comparison types could make these tests look wrong while preserving the raw bits.
- Store tests assume stack arrays are sufficiently aligned and that casting typed array pointers to `*mut u8` is acceptable for the wrapper ABI. They only test offset `0`; nonzero offsets and misalignment behavior are not covered.
- The slide tests contain stale-looking comments (`// let c = 5 as i32;`) while the actual call uses `2`. This is harmless to execution but can mislead readers trying to infer the tested count.
- A few expected values use large decimal literals at type boundaries, for example `18446744073709551615`, `18446744073709551609`, `9223372036854775802`, and signed minimum/maximum constants. These are useful boundary checks but sensitive to inferred literal type changes if the surrounding vector constructor type changes.
- This is test code only. It increases confidence in earlier wrappers but does not itself document or enforce the public API contract outside test builds.

## Unresolved Cross-Chunk References

- The start of `test_msa_mul_q_w` is in the previous chunk; this report can only see its expected vector and assertion.
- The test module imports, including `simd_test`, `mem`, and all SIMD/vector names, are outside this line range and must be read earlier in the file for full compilation context.
- Every `__msa_*` wrapper under test is defined earlier in `msa.rs`; this chunk verifies behavior but does not show the wrapper bodies, target-feature attributes, immediate constification macros, or `assert_instr` annotations.
- Low-level `msa_*` compiler intrinsics and vector type aliases such as `v16i8`, `v8i16`, `v4i32`, and `v2i64` are not defined in this chunk.
- The behavior of `stdarch_test::simd_test` and how it enables/skips MSA tests belongs to the external stdarch test framework.
- There may be additional tests for the same wrappers in earlier chunks or compiler-level instruction checks on the wrapper definitions; this chunk only records the runtime value tests visible in lines 16162-18448.

