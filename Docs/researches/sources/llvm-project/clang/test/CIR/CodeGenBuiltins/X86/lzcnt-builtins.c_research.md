# Research: sources/llvm-project/clang/test/CIR/CodeGenBuiltins/X86/lzcnt-builtins.c

Source group: `group-005067-69c6cf79f07d`
Grouped report: `Docs/researches/groups/group-005067-69c6cf79f07d_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGenBuiltins/X86/lzcnt-builtins.c`
- Purpose: scalar LZCNT lowering coverage for 16/32/64-bit variants and the `_lzcnt_u*` aliases.
- Key symbols/config: includes `<immintrin.h>`; tests `__lzcnt16`, `__lzcnt32`, `__lzcnt64`, `_lzcnt_u32`, `_lzcnt_u64`. All lower to `llvm.ctlz.*` with `is_zero_undef=false`.
- Integration/risk/study notes: this is the leading-zero counterpart to the BMI test. Useful study point is that multiple source-level spellings collapse to the same LLVM intrinsic family, so frontend builtin selection rather than LLVM lowering is the main thing under test.
