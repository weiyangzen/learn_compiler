# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_xar.c

Source group: `group-005156-e4d3e04e2c6b`
Grouped report: `Docs/researches/groups/group-005156-e4d3e04e2c6b_research.md`

Exact per-file section was not found in the grouped report; the full grouped report is retained below.

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_sublbt.c`
- Purpose/config: CodeGen test for `svsublbt` signed widening subtract intrinsics, built under AArch64 with `+sve +sve2`, `-fclang-abi-compat=latest`, and both normal vs `SVE_OVERLOADED_FORMS`, plus C and C++ name mangling checks.
- Important symbols/deps: `SVE_ACLE_FUNC` abstracts overloaded/non-overloaded spellings from `<arm_sve.h>`; functions cover `svsublbt_s16/s32/s64` and scalar-broadcast `_n_` forms. `FileCheck` expects direct lowering to `llvm.aarch64.sve.ssublbt.*`.
- Integration/risk/study notes: This is a header-to-IR contract test for Clang’s ACLE lowering, not runtime behavior. Coverage is signed-only and unpredicated; scalar forms mainly verify splat generation (`insertelement` + `shufflevector`) before the intrinsic call.

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_sublt.c`
- Purpose/config: Verifies `svsublt`/`svsublt_u*` lowering for SVE2 widening subtract-long “top” operations across C/C++ and overloaded/non-overloaded forms, with ABI-compat mode enabled.
- Important symbols/deps: Uses the shared `SVE_ACLE_FUNC` macro and `<arm_sve.h>` types; covers signed and unsigned vector forms plus `_n_` scalar forms. Checks map to `llvm.aarch64.sve.ssublt.*` or `llvm.aarch64.sve.usublt.*`.
- Integration/risk/study notes: Confirms type-directed intrinsic selection and scalar splat formation. It does not test predicate variants or invalid overload resolution; unsigned behavior is only validated through intrinsic name selection, not numerical examples.

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_subltb.c`
- Purpose/config: Tests signed `svsubltb` widening subtract-long lowering under `+sve +sve2`, again across C/C++ and overloaded spellings.
- Important symbols/deps: `svsubltb_s16/s32/s64` and `_n_` scalar forms come from `<arm_sve.h>` via `SVE_ACLE_FUNC`; expected IR uses `llvm.aarch64.sve.ssubltb.*`.
- Integration/risk/study notes: This file is a narrow regression surface for the `subltb` spelling only, separating it from `sublt`/`sublbt` opcode selection. No unsigned or predicated variants are covered here.

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_subwb.c`
- Purpose/config: Verifies SVE2 “subtract widen bottom” ACLE builtins `svsubwb_*` for signed and unsigned element sizes without ABI-compat flags, in both C and C++.
- Important symbols/deps: Tests `svsubwb_{s,u}{16,32,64}` and scalar `_n_` forms through `SVE_ACLE_FUNC`; `<arm_sve.h>` tuple-free vector types lower to `llvm.aarch64.sve.ssubwb.*` / `usubwb.*`.
- Integration/risk/study notes: Confirms correct mixed-width operand lowering where `op1` is already widened and `op2` is narrower. Scalar coverage only checks broadcast formation; no checks exist for top-half variants or predicate-controlled semantics.

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_subwt.c`
- Purpose/config: Companion CodeGen coverage for SVE2 `svsubwt_*` “subtract widen top” forms, built with `+sve +sve2` in C/C++ and overloaded modes.
- Important symbols/deps: Covers signed and unsigned element families plus `_n_` scalar forms, all routed through `SVE_ACLE_FUNC` and checked against `llvm.aarch64.sve.ssubwt.*` / `usubwt.*`.
- Integration/risk/study notes: The value of this file is opcode discrimination between `subwb` and `subwt` for the same source-level type shapes. It does not validate lane selection semantically, only that Clang chooses the expected intrinsic and emits scalar splats when required.

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_tbl2.c`
- Purpose/config: Tests 2-register table lookup ACLE builtins `svtbl2_*` for integer, floating-point, and bfloat16 SVE2 data types.
- Important symbols/deps: `sv*t*x2_t` tuple inputs are passed through `SVE_ACLE_FUNC`; `FileCheck` matches coercion of the 2-tuple into two intrinsic operands (`DATA_COERCE0/1`) and lowering to `llvm.aarch64.sve.tbl2.*`. Dependencies are `<arm_sve.h>` and standard SVE2 feature flags.
- Integration/risk/study notes: This is important ABI/tooling coverage because tuple argument lowering and C++ mangled names are easy to regress. It does not test out-of-range index semantics or larger `tblN` families.

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_tbx.c`
- Purpose/config: Covers `svtbx_*`, the table extension lookup with fallback vector, under `+sve +sve2` and ABI-compat mode.
- Important symbols/deps: Uses `SVE_ACLE_FUNC` with scalar vector data rather than tuples; tests integer, float, and bf16 families and expects `llvm.aarch64.sve.tbx.*`.
- Integration/risk/study notes: The key integration point is preservation of the explicit fallback operand in IR, unlike `tbl2`. There is no masking variant here, so fallback semantics are only represented by operand order in the intrinsic call.

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_uqadd.c`
- Purpose/config: Large coverage file for predicated `svuqadd` signed-result/unsigned-addend saturating add builtins, with `_m`, `_z`, `_x`, and scalar `_n_` forms.
- Important symbols/deps: `SVE_ACLE_FUNC` dispatches `<arm_sve.h>` builtins; `FileCheck` verifies `svbool_t` narrowing via `llvm.aarch64.sve.convert.from.svbool.*`, zeroing via `select` for `_z`, and lowering to `llvm.aarch64.sve.suqadd.*`.
- Integration/risk/study notes: This is primarily a predicate-policy regression test for Clang’s SVE ACLE lowering. It only covers signed destination variants in this file, and the inline `CHECKA-LABEL` comments look like inert autogenerated leftovers rather than meaningful checks.

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_whilege.c`
- Purpose/config: Tests scalar-counter predicate generators `svwhilege_*` for signed and unsigned 32-bit and 64-bit counters across `b8/b16/b32/b64` predicate granularities.
- Important symbols/deps: Signed cases lower to `llvm.aarch64.sve.whilege.*`; unsigned cases map to `whilehs.*`. Non-`b8` results require `llvm.aarch64.sve.convert.to.svbool.*` to normalize lane-sized predicates into `svbool_t`.
- Integration/risk/study notes: This file is valuable for confirming that source signedness changes the LLVM intrinsic family. It does not cover 8/16-bit scalar counters or loop usage, only direct intrinsic selection and predicate-width conversion.

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_whilegt.c`
- Purpose/config: Companion to `whilege`, checking `svwhilegt_*` scalar-comparison predicate generation for signed and unsigned 32/64-bit counters.
- Important symbols/deps: Signed cases use `llvm.aarch64.sve.whilegt.*`; unsigned cases use `whilehi.*`. As in `whilege`, `b16/b32/b64` variants require conversion back to canonical `svbool_t`.
- Integration/risk/study notes: The main study point is the signed/unsigned split between `whilegt` and `whilehi`. Coverage stays at direct CodeGen level and does not validate boundary values or front-end diagnostics.

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_whilerw.c`
- Purpose/config: Verifies pointer-based `svwhilerw_*` predicate generators for read-while progression over typed pointers.
- Important symbols/deps: Tests signed, unsigned, float, and bf16 pointer overloads from `<arm_sve.h>`; suffixes select `llvm.aarch64.sve.whilerw.{b,h,s,d}.*`, with conversion back to `svbool_t` for wider element sizes.
- Integration/risk/study notes: This is overload-resolution and element-width mapping coverage, especially relevant for typed pointers and C++ mangling. No alternate address spaces or non-`const` pointer distinctions are exercised.

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_whilewr.c`
- Purpose/config: Mirrors `whilerw` for `svwhilewr_*`, validating write-while predicate generation from pointer pairs.
- Important symbols/deps: Same `SVE_ACLE_FUNC` and `<arm_sve.h>` setup as `whilerw`; expected IR calls `llvm.aarch64.sve.whilewr.{b,h,s,d}.*` plus `convert.to.svbool.*` where needed.
- Integration/risk/study notes: Separating `whilewr` from `whilerw` matters because the names are close and easy to mis-lower in the header or builtins table. The file checks type suffix routing only, not behavioral differences on aliasing or pointer ordering.

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2p1-intrinsics/acle_sve2p1_bfadd.c`
- Purpose/config: Tests bf16 addition ACLE forms in the SVE2.1/SME-enabled area, using `+sve-b16b16` and optional SME/SME2; IR is normalized through `opt mem2reg,instcombine,tailcallelim`.
- Important symbols/deps: `MODE_ATTR` expands to `__arm_streaming` when `__ARM_FEATURE_SME` is set, ensuring the same builtin works in streaming mode. `SVE_ACLE_FUNC` here has 3 arguments, and checks cover `_m/_z/_x` plus scalar `_n_` forms lowering to `llvm.aarch64.sve.fadd.*` or `fadd.u.*`.
- Integration/risk/study notes: This file tests both bf16 arithmetic lowering and SME streaming-mode compatibility. The `_x` path’s `.u` intrinsic variant and scalar splat formation are notable codegen details; no exception/NaN behavior is exercised.

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2p1-intrinsics/acle_sve2p1_bfclamp.c`
- Purpose/config: Minimal unpredicated bf16 clamp test for SVE2.1 with `+sve2 +sve2p1 +sve-b16b16`.
- Important symbols/deps: Single function `test_svclamp_bf16` uses `SVE_ACLE_FUNC` and expects direct lowering to `llvm.aarch64.sve.fclamp.nxv8bf16`.
- Integration/risk/study notes: This is a narrow smoke test for the builtin-to-intrinsic mapping, with no predication, scalar, or SME streaming cases. Because coverage is tiny, regressions in alternate spellings or lane forms would need separate tests.

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2p1-intrinsics/acle_sve2p1_bfmax.c`
- Purpose/config: Predicated bf16 max coverage under `+sve-b16b16`, with optional SME streaming support and `opt`-normalized IR.
- Important symbols/deps: `MODE_ATTR` and the 3-argument `SVE_ACLE_FUNC` mirror other bf16 files; checks span `_m/_z/_x` and `_n_` scalar forms, lowering to `llvm.aarch64.sve.fmax.*` or `fmax.u.*`.
- Integration/risk/study notes: Main integration value is validating predicate policy lowering for bf16 in both standard SVE and SME streaming contexts. It does not probe NaN-selection semantics beyond choosing `fmax` rather than `fmaxnm`.

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2p1-intrinsics/acle_sve2p1_bfmaxnm.c`
- Purpose/config: Same structure as `bfmax`, but for numeric-max semantics via `svmaxnm` bf16 builtins.
- Important symbols/deps: Checks route to `llvm.aarch64.sve.fmaxnm.*` / `fmaxnm.u.*`; `_m/_z/_x` and scalar `_n_` forms are all present, gated by `MODE_ATTR` when SME is available.
- Integration/risk/study notes: The important distinction from `bfmax` is intrinsic family selection (`fmaxnm` vs `fmax`), which affects NaN handling. This file stays purely at codegen-selection level and does not compare numeric outcomes.

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2p1-intrinsics/acle_sve2p1_bfmin.c`
- Purpose/config: Predicated bf16 minimum tests for SVE/SME environments with `+sve-b16b16`.
- Important symbols/deps: Uses the same macro/streaming scaffold as other bf16 arithmetic files; expected IR is `llvm.aarch64.sve.fmin.*` or `fmin.u.*`, with scalar `_n_` forms materialized through bf16 splats.
- Integration/risk/study notes: Good regression coverage for predicate modes and scalar broadcasts on bf16 min operations. As with `bfmax`, NaN-specific alternate semantics are not represented here; those are separated into `bfminnm`.

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2p1-intrinsics/acle_sve2p1_bfminnm.c`
- Purpose/config: Numeric-minimum bf16 companion to `bfmin`, again checked in both standard SVE and SME streaming contexts.
- Important symbols/deps: `FileCheck` expects `llvm.aarch64.sve.fminnm.*` / `fminnm.u.*`; the file includes `_m/_z/_x` and scalar `_n_` coverage using the same `MODE_ATTR` and `SVE_ACLE_FUNC` pattern.
- Integration/risk/study notes: This file’s value is preserving correct front-end routing to the `nm` intrinsic family. It does not cover diagnostics, invalid scalar types, or runtime NaN corner cases.

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2p1-intrinsics/acle_sve2p1_bfmla.c`
- Purpose/config: Tests bf16 fused multiply-add builtins `svmla` with predicate modes and scalar third-operand forms, under `+sve-b16b16` and optional SME streaming.
- Important symbols/deps: `MODE_ATTR` supports streaming-mode parsing; checks validate `llvm.aarch64.sve.fmla.*` / `fmla.u.*`, plus bf16 scalar splats for `_n_` forms. IR normalization through `opt` removes O0 noise.
- Integration/risk/study notes: This is a representative multi-operand ACLE lowering test, useful for catching operand ordering bugs. It only samples vector-wide forms; lane-immediate behavior is split into a dedicated file.

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2p1-intrinsics/acle_sve2p1_bfmla_lane.c`
- Purpose/config: Verifies unpredicated bf16 lane FMLA builtins with explicit immediate lane indices under `+sve2 +sve2p1 +sve-b16b16`.
- Important symbols/deps: Three test functions pass lane indices `1`, `3`, and `7`; `FileCheck` expects `llvm.aarch64.sve.fmla.lane.nxv8bf16(..., i32 imm)`.
- Integration/risk/study notes: This is immediate-encoding coverage rather than predicate-policy coverage. Only valid lane values are sampled, so out-of-range diagnostic behavior is not visible here.

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2p1-intrinsics/acle_sve2p1_bfmls.c`
- Purpose/config: Companion bf16 fused multiply-subtract test suite for `svmls`, structured like `bfmla` with `_m/_z/_x` and scalar `_n_` forms.
- Important symbols/deps: Expects lowering to `llvm.aarch64.sve.fmls.*` / `fmls.u.*`; `MODE_ATTR` keeps the builtins valid in SME streaming mode, and scalar bf16 operands are expanded with splats.
- Integration/risk/study notes: Useful for guarding opcode selection and operand ordering where add/sub forms are easy to confuse. The file remains purely IR-mapping coverage and does not test lane-immediate variants.

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2p1-intrinsics/acle_sve2p1_bfmls_lane.c`
- Purpose/config: Lane-immediate bf16 FMLS tests for SVE2.1, paralleling `bfmla_lane`.
- Important symbols/deps: Functions use immediate indices `1`, `3`, and `7`; expected IR calls are `llvm.aarch64.sve.fmls.lane.nxv8bf16` with the encoded lane literal.
- Integration/risk/study notes: The file isolates immediate-lane lowering for subtractive fused multiply forms. Like the FMLA lane file, it checks only valid constants and does not cover predicated or scalar-broadcast variants.
