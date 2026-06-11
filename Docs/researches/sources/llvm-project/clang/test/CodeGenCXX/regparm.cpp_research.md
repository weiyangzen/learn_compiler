# Research: sources/llvm-project/clang/test/CodeGenCXX/regparm.cpp

Source group: `group-005794-ac6c95118eb8`
Grouped report: `Docs/researches/groups/group-005794-ac6c95118eb8_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/regparm.cpp`
i386-focused test for `regparm(N)` on references and by-value aggregates. It checks whether small POD-like structs are coerced into `inreg` scalars while non-trivial or empty-ish aggregates are passed indirectly, making it a compact ABI-lowering reference.
