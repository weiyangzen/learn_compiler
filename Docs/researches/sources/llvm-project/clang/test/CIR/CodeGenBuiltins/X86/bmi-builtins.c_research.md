# Research: sources/llvm-project/clang/test/CIR/CodeGenBuiltins/X86/bmi-builtins.c

Source group: `group-005067-69c6cf79f07d`
Grouped report: `Docs/researches/groups/group-005067-69c6cf79f07d_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGenBuiltins/X86/bmi-builtins.c`
- Purpose: basic BMI lowering coverage for trailing-zero-count intrinsics.
- Key symbols/config: includes `<immintrin.h>` and tests `__tzcnt_u16`, `__tzcnt_u32`, and on `__x86_64__`, `__tzcnt_u64`. All map to `llvm.cttz.*` with the `is_zero_undef` flag set to `false`.
- Integration/risk/study notes: small file, but it establishes CIR parity for scalar builtin-to-intrinsic lowering and target-width specialization. The explicit `false` flag matters semantically; using `true` would change zero-input behavior.
