# Research: sources/llvm-project/clang/test/CIR/CodeGenBuiltins/X86/avx512-select-builtins.c

Source group: `group-005065-517b6767c829`
Grouped report: `Docs/researches/groups/group-005065-517b6767c829_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGenBuiltins/X86/avx512-select-builtins.c`
Purpose: broad coverage for AVX-512/AVX10-style masked select builtins over integer, fp16, bf16, float, double, and scalar-lane variants.

Important symbols/configuration: feature `+avx10.2`; vector forms use `__builtin_ia32_select{b,w,d,q,ph,pbf,ps,pd}_*` and lower to `cir.vec.ternary` / LLVM `select`. Some narrower forms require mask reshaping with `cir.cast bitcast` or `cir.vec.shuffle`; scalar forms (`selectsh/sbf/ss/sd`) explicitly `extractelement`, select a scalar, and `insertelement` back.

Dependencies/integration role: depends on `<immintrin.h>` mask/vector typedefs and exercises CIR’s mask-lane adaptation logic across many widths and element types.

Risks/study notes: this file is the densest mask-semantics reference in the set. Pay attention to where mask widths match vector lanes directly versus where low bits are shuffled/extracted; those are common failure points in vector builtin lowering.
