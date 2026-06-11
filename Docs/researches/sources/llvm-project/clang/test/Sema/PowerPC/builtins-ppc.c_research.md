# Research: sources/llvm-project/clang/test/Sema/PowerPC/builtins-ppc.c

Source group: `group-006041-20cea94e63dc`
Grouped report: `Docs/researches/groups/group-006041-20cea94e63dc_research.md`

## `sources/llvm-project/clang/test/Sema/PowerPC/builtins-ppc.c`
Purpose: mixed feature-gated builtin tests selected by `TEST_HTM`, `TEST_CRYPTO`, and `TEST_MAXMIN`. Important symbols are HTM builtins like `__builtin_tbegin`, crypto sigma builtins, and PPC max/min builtins with long-double ABI distinctions. Role: this file checks that unrelated PPC builtin families all reject bad immediates or wrong scalar types under the right target feature sets.
