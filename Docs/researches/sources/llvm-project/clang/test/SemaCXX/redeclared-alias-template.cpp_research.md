# Research: sources/llvm-project/clang/test/SemaCXX/redeclared-alias-template.cpp

Source group: `group-006076-001b9188e3a2`
Grouped report: `Docs/researches/groups/group-006076-001b9188e3a2_research.md`

## `sources/llvm-project/clang/test/SemaCXX/redeclared-alias-template.cpp`
Checks alias-template redeclaration rules, including mismatched underlying types, mismatched template parameter counts, equivalent dependent forms, and downstream lookup impact. Important symbols are alias templates `A`, `B`, `FInt`, `SXRInt`, and `FilterLookup::f`. Integration role is declaration merging and canonicalization for alias templates; study note is that the “ok, redeclaration” case shows normalization through `typename` and template aliases.
