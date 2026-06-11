# Research: sources/llvm-project/clang/test/CodeGen/attr-target-clones-aarch64.c

Source group: `group-005753-c2a9a2cb9504`
Grouped report: `Docs/researches/groups/group-005753-c2a9a2cb9504_research.md`

## `sources/llvm-project/clang/test/CodeGen/attr-target-clones-aarch64.c`
Purpose: extensive AArch64 function multiversioning coverage for `target_clones`, including clone emission, ifunc resolvers, inline definitions, default variants, duplicate-feature handling, and no-FMV fallback when `-fmv` is disabled. Key symbols are `ftc*`, `foo`, `main`, `__aarch64_cpu_features`, and the generated `.resolver` functions with feature-bit masks. Integration role is ABI-heavy multiversion lowering; risk is very high because checks pin exact resolver control flow, feature masks, linkage kinds, and attribute sets.
