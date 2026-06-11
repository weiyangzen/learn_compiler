# Research: sources/llvm-project/clang/test/CodeGen/X86/fexcess-precision.c

Source group: `group-005733-7a1efc6e7e6b`
Grouped report: `Docs/researches/groups/group-005733-7a1efc6e7e6b_research.md`

## `sources/llvm-project/clang/test/CodeGen/X86/fexcess-precision.c`
Analogous to the bf16 file, but for `_Float16`, checking whether `a * b + c * d` is emitted in native half, widened to `float`, or widened further by `-ffp-eval-method=double|extended`, with and without `+avx512fp16`. Important symbols are again `f` and `getFEM`, and the notable configuration axes are `-ffloat16-excess-precision=*`, `-ffp-contract=on`, and unsafe-math options.

Integration-wise, this validates that frontend precision policy, target half support, and FMA contraction interact as intended, including `llvm.fmuladd.f16|f64|f80` selection and the constant value of `__FLT_EVAL_METHOD__`. Main risk is narrow expression coverage; study note: compare this file directly with the bf16 variant to see where feature flags (`+avx512fp16` vs `+fullbf16`) change native emission.
