# Research: sources/llvm-project/clang/test/Driver/arch-specific-libdir-rpath.c

Source group: `group-005804-93a01b56ec26`
Grouped report: `Docs/researches/groups/group-005804-93a01b56ec26_research.md`

## `sources/llvm-project/clang/test/Driver/arch-specific-libdir-rpath.c`
Purpose: verifies that resource-dir arch-specific runtime library subdirectories are added to `-L`, and conditionally to `-rpath`, for sanitizer/OpenMP cases on Linux and Android, plus a per-target runtime-dir layout variant. Integration role: important driver coverage for runtime search path injection policy. Risks are path-layout sensitivity and policy coupling to `-shared-libasan`, `-frtlib-add-rpath`, and `-fopenmp`.
