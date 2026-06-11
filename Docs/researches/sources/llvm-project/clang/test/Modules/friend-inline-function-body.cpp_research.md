# Research: sources/llvm-project/clang/test/Modules/friend-inline-function-body.cpp

Source group: `group-005838-576aa98aeaf5`
Grouped report: `Docs/researches/groups/group-005838-576aa98aeaf5_research.md`

## `sources/llvm-project/clang/test/Modules/friend-inline-function-body.cpp`
Purpose: reproduces an issue where inline friend function bodies from macro-generated strong-int types could be mishandled across multiple modules. Key symbols: `StrongInt2`, `AbslHashValue`, `DEFINE_STRONG_INT_TYPE`, `CALL_HASH`. Role: merge/codegen robustness regression for friend functions instantiated in several modules. Risk: macro expansion and include order drive the bug.
