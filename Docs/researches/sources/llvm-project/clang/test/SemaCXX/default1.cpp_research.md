# Research: sources/llvm-project/clang/test/SemaCXX/default1.cpp

Source group: `group-006071-97f307cbe60b`
Grouped report: `Docs/researches/groups/group-006071-97f307cbe60b_research.md`

## `sources/llvm-project/clang/test/SemaCXX/default1.cpp`
Purpose: covers baseline default-argument rules: redefinition, merging across declarations/scopes, conversion of default expressions, and delayed template instantiation from unused defaults. Important symbols include `f/g/h`, local shadowing in `i/i2`, `PR20769`, `g1/g2/g3`, and `PR47682`; C++11 enables constexpr/template cases. Integration role: this is a core parser+Sema default-argument regression net; risk comes from name lookup, scope merging, and when template defaults are instantiated.
