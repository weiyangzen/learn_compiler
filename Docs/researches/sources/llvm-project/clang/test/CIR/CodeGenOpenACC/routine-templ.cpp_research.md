# Research: sources/llvm-project/clang/test/CIR/CodeGenOpenACC/routine-templ.cpp

Source group: `group-005089-49075b1311fd`
Grouped report: `Docs/researches/groups/group-005089-49075b1311fd_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGenOpenACC/routine-templ.cpp`
Purpose: ensures function template instantiations inherit routine metadata when a primary template is marked `#pragma acc routine seq`. Important symbols: templated `func<T>()`, `use()`, and separate checks for `int` and `float` instantiations. Dependencies/integration: touches template instantiation plus per-instantiation CIR function emission. Risks/study notes: this is a minimal proof that routine metadata is attached to specializations, not just the template pattern.
