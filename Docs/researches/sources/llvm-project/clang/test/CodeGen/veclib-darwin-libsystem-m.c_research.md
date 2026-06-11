# Research: sources/llvm-project/clang/test/CodeGen/veclib-darwin-libsystem-m.c

Source group: `group-005776-1bf0a72588ea`
Grouped report: `Docs/researches/groups/group-005776-1bf0a72588ea_research.md`

## `sources/llvm-project/clang/test/CodeGen/veclib-darwin-libsystem-m.c`
Purpose: ensures `-fveclib=Darwin_libsystem_m` reaches LLVM vectorization so loop vectorization can emit `_simd_sin_f4`. `apply_sin` is the single loop under test; risk is veclib selection being lost before vectorizer cost-model/codegen.
