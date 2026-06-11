# Research: sources/llvm-project/clang/test/CIR/CodeGenBuiltins/AArch64/acle_sve_dup.c

Source group: `group-005065-517b6767c829`
Grouped report: `Docs/researches/groups/group-005065-517b6767c829_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGenBuiltins/AArch64/acle_sve_dup.c`
Purpose: large conformance test for AArch64 SVE `svdup*`/`svdup_lane*` ACLE builtins across signed, unsigned, and floating-point element types and predication modes.

Important symbols/configuration: requires `aarch64-registered-target`, `+sve`, and optionally `__ARM_FEATURE_SME` for `MODE_ATTR`; `SVE_ACLE_FUNC` abstracts overloaded vs non-overloaded ACLE spellings. Core intrinsics checked are `llvm.aarch64.sve.dup.*`, `llvm.aarch64.sve.convert.from.svbool.*`, and `llvm.aarch64.sve.tbl.*`; CIR mirrors these with `cir.call_llvm_intrinsic`, `cir.vec.splat`, and `#cir.zero/#cir.undef`.

Dependencies/integration role: depends on `<arm_sve.h>` type aliases and the ACLE naming model. It validates that CIR lowers frontend SVE builtins to the same scalable-vector LLVM intrinsics OGCG uses.

Risks/study notes: predicate conversion is a recurring correctness point for element widths narrower than `svbool_t`. The file is intentionally repetitive because each width/type/mode combination can regress independently.
