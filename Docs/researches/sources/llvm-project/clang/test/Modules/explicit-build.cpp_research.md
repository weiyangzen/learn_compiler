# Research: sources/llvm-project/clang/test/Modules/explicit-build.cpp

Source group: `group-005838-576aa98aeaf5`
Grouped report: `Docs/researches/groups/group-005838-576aa98aeaf5_research.md`

## `sources/llvm-project/clang/test/Modules/explicit-build.cpp`
Purpose: comprehensive explicit-build regression covering chained modules, mixed implicit/explicit builds, duplicate logical modules, bad/nonexistent module files, transitive availability, and stale/changed dependent PCM detection. Role: core test for `-fmodule-file=` semantics. Risks/study notes: build graph and error-note chains are the main content.
