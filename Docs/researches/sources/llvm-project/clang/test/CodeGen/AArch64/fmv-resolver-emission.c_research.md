# Research: sources/llvm-project/clang/test/CodeGen/AArch64/fmv-resolver-emission.c

Source group: `group-005103-af361b4d6523`
Grouped report: `Docs/researches/groups/group-005103-af361b4d6523_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/fmv-resolver-emission.c`
Purpose: tests when Clang emits FMV ifuncs/resolvers versus plain declarations, based on default-version presence, use sites, linkage, and `target_clones`.
Important symbols/configuration: many small cases including `used_before_default_def`, `used_after_default_decl`, `used_no_default`, `not_used_with_default`, `indirect_use`, `internal_func`, `linkonce_func`, `clones_with_default`, and `clones_without_default`.
Dependencies/integration role: validates emission policy for `weak_odr ifunc`, `internal ifunc`, resolver bodies calling `__init_cpu_features_resolver`, direct calls, and taking the address of an ifunc for indirect calls.
Risks/study notes: this is policy-heavy rather than feature-heavy; the interesting part is symbol and resolver emission timing, not dispatch complexity. It is the main reference in this set for how FMV interacts with linkage and whether a default definition is present or only declared.
