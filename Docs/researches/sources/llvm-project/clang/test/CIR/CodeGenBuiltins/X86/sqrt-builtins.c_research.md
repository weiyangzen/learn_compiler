# Research: sources/llvm-project/clang/test/CIR/CodeGenBuiltins/X86/sqrt-builtins.c

Source group: `group-005067-69c6cf79f07d`
Grouped report: `Docs/researches/groups/group-005067-69c6cf79f07d_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGenBuiltins/X86/sqrt-builtins.c`
- Purpose: tests x86-specific sqrt builtins for AVX512 vectors of half, float, and double.
- Key symbols/config: locally defines `__m512`, `__m512d`, and `__m512h`; OGCG run enables `+avx512f +avx512fp16`. Builtins `__builtin_ia32_sqrtph512`, `sqrtps512`, and `sqrtpd512` all lower to `cir.sqrt` and `llvm.sqrt` vector intrinsics.
- Integration/risk/study notes: this is a clean example where x86 builtin lowering canonicalizes directly to target-independent math IR. The immediate argument `4` is present at source level but irrelevant to the checked IR, so it is useful for spotting ignored/consumed builtin control operands.
