# Research: sources/llvm-project/clang/test/CodeGen/builtins-nvptx-native-half-type-native.c

Source group: `group-005758-d425bb645330`
Grouped report: `Docs/researches/groups/group-005758-d425bb645330_research.md`

## `sources/llvm-project/clang/test/CodeGen/builtins-nvptx-native-half-type-native.c`
- Purpose: CodeGen test for NVPTX native half-type builtins when `__fp16` is used directly, without `-fnative-half-type` feature-matrix complications.
- Important setup: requires NVPTX target; compiled for `sm_86` with `+ptx72` and `-fcuda-is-device`. Defines `__device__` and `__fp16v2`.
- Important symbols: `nvvm_native_half_types()` exercises scalar and vector half builtins for approximate exponentiation, FMA variants, min/max variants, `ldg`, and `ldu`, with checks against `llvm.nvvm.*f16*` and `*f16x2*` intrinsics.
- Dependencies/integration: validates builtin signatures that accept raw `__fp16` / `<2 x __fp16>` values and confirms global-load lowering (`!invariant.load`) versus `ldu` intrinsic calls.
- Risks/study notes: this is mostly a dense API-surface test. Distinguish `ldg` lowering as invariant loads from `ldu` lowering as explicit NVVM intrinsics; that difference is central in NVPTX builtin behavior.
