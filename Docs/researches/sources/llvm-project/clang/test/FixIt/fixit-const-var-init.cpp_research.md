# Research: sources/llvm-project/clang/test/FixIt/fixit-const-var-init.cpp

Source group: `group-005821-fe87a50a23da`
Grouped report: `Docs/researches/groups/group-005821-fe87a50a23da_research.md`

## `sources/llvm-project/clang/test/FixIt/fixit-const-var-init.cpp`
Parseable-fixit test for missing initializers on `const` and `constexpr` variables, including templates, partial/full specializations, and a `const` function pointer. It checks exact inserted defaults (`= 0`, `= 0.0`, `= nullptr`) at the declaration site. Risk: because it spans several declaration forms, it is a concise reference for Clang’s default initializer heuristics.
