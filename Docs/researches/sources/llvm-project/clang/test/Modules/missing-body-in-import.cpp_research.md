# Research: sources/llvm-project/clang/test/Modules/missing-body-in-import.cpp

Source group: `group-005839-030cd614afc5`
Grouped report: `Docs/researches/groups/group-005839-030cd614afc5_research.md`

## `sources/llvm-project/clang/test/Modules/missing-body-in-import.cpp`
Purpose/role: crash regression for importing modules whose exported templates depend on bodies containing compile errors. Important symbols/configuration: module `mod1` exports template `A` with broken constructor body, `B` with NTTP of type `A<1,1>`, module `mod2` derives from `B<A{"a","b"}>`, module `mod3` reexports `mod2`, and `main.cpp` merely imports `mod3`. Dependencies/integration: uses `-fallow-pcm-with-compiler-errors` through a chain of three explicit module files. Risks/study notes: key guarantee is “no crash” despite invalid imported templates and missing constant-expression bodies.
