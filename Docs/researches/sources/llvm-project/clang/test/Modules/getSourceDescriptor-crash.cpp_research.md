# Research: sources/llvm-project/clang/test/Modules/getSourceDescriptor-crash.cpp

Source group: `group-005838-576aa98aeaf5`
Grouped report: `Docs/researches/groups/group-005838-576aa98aeaf5_research.md`

## `sources/llvm-project/clang/test/Modules/getSourceDescriptor-crash.cpp`
Purpose: crash regression for debug info source descriptor generation when the same module/imported header is seen twice. Dependency: `h1.h`. Role: ensures DIImportedEntity/DIModule emission remains stable. Risk: debug-info only.
