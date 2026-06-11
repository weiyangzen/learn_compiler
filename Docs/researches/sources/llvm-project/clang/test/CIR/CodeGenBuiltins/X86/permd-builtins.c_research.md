# Research: sources/llvm-project/clang/test/CIR/CodeGenBuiltins/X86/permd-builtins.c

Source group: `group-005067-69c6cf79f07d`
Grouped report: `Docs/researches/groups/group-005067-69c6cf79f07d_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGenBuiltins/X86/permd-builtins.c`
- Purpose: tests constant-immediate permutation builtins that lower to vector shuffles for 256-bit and 512-bit integer and double vectors.
- Key symbols/config: requires `+avx512vl`; covers `__builtin_ia32_permdi{256,512}` and `__builtin_ia32_permdf{256,512}`. Inputs are local GNU vector typedefs like `__v4di`, `__v8di`, `__v4df`, `__v8df`.
- Integration/risk/study notes: there are no target intrinsics here; correctness depends on frontend shuffle-mask synthesis from the immediate. This is a good compact reference for constant-lane permutation lowering in CIR.
