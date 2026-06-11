# Research: sources/llvm-project/clang/test/CodeGenCXX/attr-target-version-riscv.cpp

Source group: `group-005780-b375d46c8798`
Grouped report: `Docs/researches/groups/group-005780-b375d46c8798_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/attr-target-version-riscv.cpp`
- Purpose: tests RISC-V `target_version` multiversioning, which is similar to `target_clones` but driven by multiple separate declarations/definitions instead of one attribute list.
- Important symbols/config: `foo1`..`foo7` model different extension sets and priority orderings; all should produce ifuncs and resolvers against `@__riscv_feature_bits`. `bar()` calls a subset just to force emission/use.
- Dependencies/integration: feature parsing, default version handling, resolver ordering, and RISC-V target-feature string generation.
- Risks: like the clone test, resolver precedence is the real contract. Study note: declaration order is not always dispatch order; explicit priorities and feature subsets dominate.
