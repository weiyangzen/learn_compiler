# Research: sources/llvm-project/clang/test/CodeGen/attr-target-x86.c

Source group: `group-005753-c2a9a2cb9504`
Grouped report: `Docs/researches/groups/group-005753-c2a9a2cb9504_research.md`

## `sources/llvm-project/clang/test/CodeGen/attr-target-x86.c`
Purpose: focused parser/IR test for single-function x86 `target(...)` attributes: CPUs, feature groups, `no-*` forms, `tune=`, x86-64 ISA levels, `avx10.1`, and `prefer-256-bit`. Key symbols are `f_default`, `f_avx_sse4_2_ivybridge`, `f_no_sse2`, `f_sse4`, `f_no_sse4`, `f_tune_sandybridge`, `f_x86_64_v2/v3/v4`, `f_avx10_1`, and the prefer-bit toggles. Integration role is direct feature-string generation; risk is exact-string brittleness as the canonical feature list evolves.
