# Research: sources/llvm-project/clang/test/Modules/diag-undefined-template.cpp

Source group: `group-005838-576aa98aeaf5`
Grouped report: `Docs/researches/groups/group-005838-576aa98aeaf5_research.md`

## `sources/llvm-project/clang/test/Modules/diag-undefined-template.cpp`
Purpose: ensures warning text for undefined function templates imported through modules points to unreachable declarations correctly. Dependencies: `hoge.h`, `shared_ptr2.h`. Role: diagnostic-path regression. Risk: uses `grep` rather than `-verify` because warning occurs during module build.
