# Research: sources/llvm-project/clang/test/Modules/merge-anon-in-extern_c.cpp

Source group: `group-005839-030cd614afc5`
Grouped report: `Docs/researches/groups/group-005839-030cd614afc5_research.md`

## `sources/llvm-project/clang/test/Modules/merge-anon-in-extern_c.cpp`
Purpose/role: verifies anonymous unions typedef’d inside `extern "C"` merge correctly across module import and local TU declaration. Important symbols/configuration: synthetic module `sys_types` defines `typedef union { bool b; } pthread_mutex_t;`, TU repeats that typedef then imports the module and declares a pointer. Dependencies/integration: self-contained pragma-built module. Risks/study notes: anonymous type identity inside linkage specs is historically tricky.
