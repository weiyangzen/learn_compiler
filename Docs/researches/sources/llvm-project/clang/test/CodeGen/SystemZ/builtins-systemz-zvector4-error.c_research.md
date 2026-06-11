# Research: sources/llvm-project/clang/test/CodeGen/SystemZ/builtins-systemz-zvector4-error.c

Source group: `group-005719-a6720cbf085b`
Grouped report: `Docs/researches/groups/group-005719-a6720cbf085b_research.md`

## `sources/llvm-project/clang/test/CodeGen/SystemZ/builtins-systemz-zvector4-error.c`
- Purpose: negative test for z16 NNP-assist half/float conversion builtins with immediate mode operands.
- Important symbols: `test_nnp_assist` exercises `vec_extend_to_fp32_hi/lo`, `vec_round_from_fp32`, `vec_convert_to_fp16`, `vec_convert_from_fp16`.
- Configuration: `-target-cpu z16`, syntax-only verification mode.
- Dependencies: `<vecintrin.h>` wrappers around `__builtin_s390_vclfnhs`, `vclfnls`, `vcrnfs`, `vcfn`, `vcnf`.
- Integration role: locks down constant-argument validation and accepted range `[0, 15]`.
- Risks: exact builtin names appear in diagnostics, so internal renames or wrapper refactors may require updates.
- Study notes: the test defines the user-facing contract for the z16 immediate control field more clearly than the positive test alone.
