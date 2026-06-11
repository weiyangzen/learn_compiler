# Research: sources/llvm-project/clang/test/CodeGen/AArch64/fmv-mix-explicit-implicit-default.c

Source group: `group-005103-af361b4d6523`
Grouped report: `Docs/researches/groups/group-005103-af361b4d6523_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/fmv-mix-explicit-implicit-default.c`
Purpose: tests how ordinary declarations/definitions interact with `target_version("default")`, both with FMV enabled and disabled.
Important symbols/configuration: six small function families covering declaration-first vs definition-first and explicit-default vs implicit-default arrangements, plus `caller1` through `caller6`. Second RUN line disables FMV with `-target-feature -fmv`.
Dependencies/integration role: with FMV enabled, default-capable functions become ifuncs with trivial resolvers returning `.default`; with FMV disabled, the same source collapses to ordinary unmangled functions and calls.
Risks/study notes: this is mostly about declaration-merging policy, not feature dispatch. It is a useful study file for when Clang chooses to synthesize an ifunc even if only a default version exists.
