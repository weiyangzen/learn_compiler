# Research: sources/llvm-project/clang/test/CIR/CodeGenOpenACC/routine-members.cpp

Source group: `group-005089-49075b1311fd`
Grouped report: `Docs/researches/groups/group-005089-49075b1311fd_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGenOpenACC/routine-members.cpp`
Purpose: covers routine pragmas on member functions, static member functions, static constexpr lambdas, and out-of-class qualified references. Important symbols: `S::MemFunc1/2/3`, `StaticMemFunc1/2/3`, `StaticLambda1/2`, `force_emit`. Dependencies/integration: combines member lookup resolution with routine metadata emission. Risks/study notes: useful for studying how direct in-class pragmas and later qualified pragmas stack, especially for `S::MemFunc2` and `S::StaticLambda2`.
