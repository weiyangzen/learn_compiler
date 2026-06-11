# Research: sources/llvm-project/clang/test/CodeGenCXX/ptrauth-apple-kext-indirect-call.cpp

Source group: `group-005793-3b0d54551f78`
Grouped report: `Docs/researches/groups/group-005793-3b0d54551f78_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/ptrauth-apple-kext-indirect-call.cpp`
Smaller kext-specific regression showing that qualified calls like `t->Templ::f()` must reference the base template vtable, forcing `Templ<int>` virtuals to instantiate in this TU. Integration role is template emission plus authenticated indirect-call lowering.
