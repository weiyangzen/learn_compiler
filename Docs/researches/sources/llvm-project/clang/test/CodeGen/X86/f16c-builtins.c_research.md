# Research: sources/llvm-project/clang/test/CodeGen/X86/f16c-builtins.c

Source group: `group-005733-7a1efc6e7e6b`
Grouped report: `Docs/researches/groups/group-005733-7a1efc6e7e6b_research.md`

## `sources/llvm-project/clang/test/CodeGen/X86/f16c-builtins.c`
Covers normal F16C builtin lowering plus compile-time evaluation, using `builtin_test_helpers.h` and `TEST_CONSTEXPR` to validate constant folding under both the legacy and new constant interpreter. Key symbols are the same conversion builtins as the constrained file, plus the `POS_HALFWAY` tie case and explicit rounding-mode tests for `_mm_cvtps_ph`, `_mm256_cvtps_ph`, and a dynamic-rounding success case via `__builtin_ia32_vcvtps2ph256`.

Its integration role is broader than pure codegen: it checks LLVM IR shape (`fpext`, `llvm.x86.vcvtps2ph.*`) and semantic results for rounding-to-nearest, +/-inf, zero, and exact dynamic rounding. Risks are that only selected values are sampled and the dynamic-rounding path is only tested for exactly representable inputs, so failure/diagnostic paths are not exercised here.
