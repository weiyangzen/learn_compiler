# Research: sources/llvm-project/clang/test/CodeGen/AArch64/fmv-duplicate-mangled-name.c

Source group: `group-005103-af361b4d6523`
Grouped report: `Docs/researches/groups/group-005103-af361b4d6523_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/fmv-duplicate-mangled-name.c`
Purpose: negative coverage for FMV cases where different declarations would produce the same mangled version name.
Important symbols/configuration: four preprocessor modes testing implicit default collisions, explicit default collisions, explicit `target_version(...;priority=...)` collisions, and `target_clones` priority collisions. Uses `-verify` diagnostics rather than `FileCheck`.
Dependencies/integration role: ensures Clang detects duplicate FMV symbol identities like `foo.default` or `foo._Maes` early and points to the previous definition.
Risks/study notes: purely semantic/diagnostic; it does not exercise resolver generation. Best read as a specification of when priority annotations do and do not make a version name unique.
