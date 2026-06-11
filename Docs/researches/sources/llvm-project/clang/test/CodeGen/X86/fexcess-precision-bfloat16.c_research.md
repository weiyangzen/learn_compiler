# Research: sources/llvm-project/clang/test/CodeGen/X86/fexcess-precision-bfloat16.c

Source group: `group-005733-7a1efc6e7e6b`
Grouped report: `Docs/researches/groups/group-005733-7a1efc6e7e6b_research.md`

## `sources/llvm-project/clang/test/CodeGen/X86/fexcess-precision-bfloat16.c`
Tests how `__bf16` arithmetic is widened or kept native for `a * b + c * d` under `-fbfloat16-excess-precision=fast|standard|none`, `-ffp-eval-method=source|double|extended`, `-ffp-contract=on`, unsafe-math flags, and optional `+fullbf16`. The two visible symbols are `f` and `getFEM`; checks distinguish native bf16 ops, promotion to `float`/`double`/`x86_fp80`, and contraction to `llvm.fmuladd.bf16|f64|f80`.

This sits at the boundary between language options and target capability: with `+fullbf16` or `none`, Clang can stay in bf16; otherwise it extends, and `__FLT_EVAL_METHOD__` is validated through `getFEM`. Risk is that only a single expression pattern is covered, so other bf16 operators, exceptions, and mixed-type promotions are left to separate tests; study note: this is the bf16 analogue of `fexcess-precision.c`.
