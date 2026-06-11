# Research: sources/llvm-project/clang/test/DebugInfo/CXX/structor-linkage-names.cpp

Source group: `group-005801-3e2dfa436307`
Grouped report: `Docs/researches/groups/group-005801-3e2dfa436307_research.md`

## `sources/llvm-project/clang/test/DebugInfo/CXX/structor-linkage-names.cpp`
Tests unified ctor/dtor declaration linkage names: enabled by default for Itanium, suppressible by flag, and absent for MS ABI; it also covers inherited constructors in `Derived`. The integration point is declaration-vs-definition `DISubprogram.linkageName` selection across ABI variants, where mixing C1/C2/C4 or D1/D2/D4 forms would mislead debuggers.
