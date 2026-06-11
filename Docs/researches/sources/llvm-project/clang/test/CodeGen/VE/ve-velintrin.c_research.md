# Research: sources/llvm-project/clang/test/CodeGen/VE/ve-velintrin.c

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/llvm-project/clang/test/CodeGen/VE/ve-velintrin.c`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/llvm-project/clang/test/CodeGen/VE/ve-velintrin.c/chunk-a51c54437007-00001-of-00002_research.md` |
| 2 | 262144-331402 | `Docs/researches/chunks/sources/llvm-project/clang/test/CodeGen/VE/ve-velintrin.c/chunk-a51c54437007-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-a51c54437007-00001-of-00002`

## `sources/llvm-project/clang/test/CodeGen/VE/ve-velintrin.c`

Purpose: Clang CodeGen regression test for NEC VE vector intrinsics exposed by `<velintrin.h>`. It compiles C to LLVM IR for `ve-unknown-linux-gnu` and uses `FileCheck` to verify each `_vel_*` builtin lowers to the expected `@llvm.ve.vl.*` intrinsic with the right operand and result types.

Important configuration:
- `// REQUIRES: ve-registered-target` gates the test on VE target support.
- `%clang_cc1 -emit-llvm -triple ve-unknown-linux-gnu -ffreestanding %s -o - | FileCheck %s`
- Uses opaque pointers in checks: `ptr %{{.*}}`.
- Most tests hard-code vector length `256` and check the final intrinsic argument as `i32 256`.

Important symbols:
- Global scalar state: `long v1, v2, v3; double vd1; float vf1;`
- VE vector registers: `__vr vr1, vr2, vr3, vr4`
- VE masks: `__vm256 vm1, vm2, vm3`; `__vm512 vm1_512, vm2_512, vm3_512`
- Test functions are `noinline` wrappers named `test_<intrinsic_suffix>`; each calls exactly one `_vel_*` intrinsic and assigns/stores the result where needed.

Covered intrinsic families in this chunk:
- Vector loads/stores/prefetch: `_vel_vld*`, `_vel_vst*`, `_vel_pfchv*`
- Scalar/vector lane and mask moves: `_vel_lsv`, `_vel_lvs*`, `_vel_lvm`, `_vel_svm`
- Broadcast, move, arithmetic, compare, min/max, logical ops: `vbrd*`, `vmv`, `vadd*`, `vsub*`, `vmul*`, `vdiv*`, `vcmp*`, `vmax*`, `vmin*`, `vand/vor/vxor/veqv`
- Packed variants using 512-bit masks: `pv*` functions with suffixes containing `M`
- Bit/count/reversal/sequence/shift/address helpers: `vldz`, `vpcnt`, `vbrv`, `vseq`, `vsll/vsrl/vsla/vsra`, `vsfa`
- Floating point arithmetic/conversion/FMA families: `vfadd/vfsub/vfmul/vfdiv/vfsqrt/vfcmp/vfmax/vfmin`, `vfmadd/vfmsb/vfnmadd/vfnmsb`, packed `pvf*`
- Floating mask generation: `vfmk*`, `vfmkw*`, `pvfmkw*`, including NaN/number predicate variants.

Dependencies and integration role:
- Depends directly on Clang’s VE intrinsic header and builtin lowering tables.
- The expected IR names encode the ABI-facing intrinsic contract: suffix letters map to operand shapes, e.g. vector `<256 x double>`, mask `<256 x i1>` / `<512 x i1>`, scalar `i64`, `i32`, `float`, `double`, and vector length `i32`.
- This file protects Clang frontend builtin signatures and CodeGen lowering, not backend instruction selection.

Risks:
- Extremely repetitive checks are prone to copy/paste mismatches between `_vel_*` call name, `CHECK-LABEL`, and expected `@llvm.ve.vl.*` name.
- Several calls pass `long` globals to intrinsics checked as `i32`; these intentionally test truncating/signature behavior but are easy to misread.
- Mask suffix case is significant: `m`/`M` distinguishes `<256 x i1>` and `<512 x i1>`.
- The provided chunk ends mid-function at `test_vfmkdgt_mvml`, so conclusions about the tail of the file are unavailable from this view.

Study notes:
- Read each test as a signature assertion: C intrinsic name plus arguments should match exactly one LLVM intrinsic call.
- The file is useful for learning VE naming conventions: suffixes describe operand/result forms, while packed variants often require 512-lane masks.
- When editing, preserve the one-wrapper-one-check pattern and verify both type spellings and suffix capitalization.

### Chunk 2: `chunk-a51c54437007-00002-of-00002`

## `sources/llvm-project/clang/test/CodeGen/VE/ve-velintrin.c`

This chunk is a Clang CodeGen regression-test slice for VE vector intrinsic wrappers. Each `test_*` function calls one `_vel_*` C intrinsic and uses `// CHECK-LABEL` plus `// CHECK:` directives to assert that Clang lowers it to the expected LLVM VE intrinsic symbol and IR signature.

Purpose:
- Verifies builtin/intrinsic lowering for VE floating compare mask creation, packed compare mask creation, reductions, gather/scatter, mask logic, control-register/system operations, packing helpers, and 512-bit mask extract/insert helpers.
- The tests are intentionally simple: assign results into globals such as `vr2`, `vr3`, `vm1`, `vm3`, `vm1_512`, or call void intrinsics directly, so FileCheck can focus on emitted intrinsic calls.

Important visible symbols and patterns:
- Mask compare families:
  - Double-style `vfmkd*`: `_vel_vfmkdgt_mvl`, `_vel_vfmkdlt_mvml`, `*nan`, `*num`, etc., lowering to `@llvm.ve.vl.vfmkd*.mvl/mvml`.
  - Single/packed-style `vfmks*` and `pvfmks*`: lower to `@llvm.ve.vl.vfmks*` and `@llvm.ve.vl.pvfmks*`.
  - 256-bit masks use `<256 x i1>` with suffixes like `.mvl`, `.mvml`.
  - 512-bit masks use `<512 x i1>` with capitalized suffixes like `.Mvl`, `.MvMl`.
- Reduction/vector arithmetic families:
  - `_vel_vsumwsx_vvl`, `_vel_vsumwzx_vvml`, `_vel_vsuml_*`, `_vel_vfsumd_*`, `_vel_vfsums_*`.
  - Result type checked as `<256 x double>`, with explicit VL constant `i32 256`.
- Min/max/reduction variants:
  - `vrmax*`, `vrmin*`, `vfrmax*`, `vfrmin*` variants test first/last, signed/zero-extended, single/double forms.
  - Two forms are covered: source-only `.vvl` and source plus accumulator/default vector `.vvvl`.
- Bitwise vector register operations:
  - `_vel_vrand_*`, `_vel_vror_*`, `_vel_vrxor_*` lower to corresponding `@llvm.ve.vl.*` intrinsics.
- Gather/scatter:
  - Gather-like `vgt*` functions return `<256 x double>` and take vector, scalar offsets/strides, optional mask, and optional passthrough vector.
  - Scatter-like `vsc*`/`vscl*` functions return `void` and test regular, no-cache `nc`, ordered `ot`, unsigned `u`, and combined variants.
- Mask operations:
  - `_vel_andm_mmm`, `_vel_orm_mmm`, `_vel_xorm_mmm`, `_vel_eqvm_mmm`, `_vel_nndm_mmm`, `_vel_negm_mm`.
  - Both 256-bit lowercase suffix and 512-bit uppercase suffix forms are checked.
- Scalar/system helpers:
  - Mask count/scan: `_vel_pcvm_sml`, `_vel_lzvm_sml`, `_vel_tovm_sml`.
  - Control register/system calls: `_vel_lcr_sss`, `_vel_scr_sss`, `_vel_tscr_ssss`, `_vel_fidcr_sss`, `_vel_fencei`, `_vel_fencem_s`, `_vel_fencec_s`, `_vel_svob`.
  - Packing: `_vel_pack_f32p`, `_vel_pack_f32a`.
  - Mask conversion: `_vel_extract_vm512u/l`, `_vel_insert_vm512u/l`.

Dependencies and configuration visible here:
- Depends on VE intrinsic declarations/types from earlier in the same file or included headers, especially globals like `vr1`, `vr2`, `vr3`, `vm1`, `vm2`, `vm*_512`, and scalars `v1`, `v2`, `v3`.
- Depends on LLVM FileCheck conventions embedded in comments.
- Uses `__attribute__((noinline))` to preserve distinct functions and stable `CHECK-LABEL` anchors.
- Uses fixed vector-length literal `256` in many tests and variable `vl` in mask-creation tests.

Integration role:
- This file sits in Clang’s VE CodeGen test suite and validates the frontend mapping from `_vel_*` builtins to LLVM IR intrinsic names/signatures.
- It is ABI/binary-tooling relevant because the checked IR signatures encode VE vector mask widths, scalar widths, pointer lowering as `ptr`, and side-effecting `void` intrinsic calls.

Risks:
- The tests are highly repetitive; copy/paste mistakes in intrinsic names, suffix capitalization, or expected mask width would silently test the wrong contract.
- The distinction between lowercase 256-bit suffixes and uppercase 512-bit suffixes is fragile and important.
- These checks validate emitted intrinsic calls, not runtime behavior or final machine instruction selection.
- Since this is a partial chunk, earlier declarations, includes, run lines, and target flags are not visible and should be reviewed before changing invocation assumptions.

Study notes:
- Read suffixes as part of the contract: `.mvl` means mask result from vector plus VL, `.mvml` adds an input mask, `.Mvl/.MvMl` use 512-bit mask forms, `.vvssl/.vvssml` encode vector/scalar/scalar plus optional mask.
- When adding a new VE intrinsic test, mirror the local pattern: one `noinline` wrapper, one label check, one exact intrinsic signature check, and assignment to an existing global of the correct vector/mask/scalar type.
- For debugging failures, first compare the expected LLVM intrinsic spelling and vector mask width before looking at backend lowering.
