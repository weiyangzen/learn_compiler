# Research: sources/llvm-project/clang/test/Modules/anon-redecl.cpp

Source group: `group-005838-576aa98aeaf5`
Grouped report: `Docs/researches/groups/group-005838-576aa98aeaf5_research.md`

## `sources/llvm-project/clang/test/Modules/anon-redecl.cpp`
Purpose: verifies anonymous-record redeclarations merge correctly across modules under local submodule visibility. Dependencies: `a.h`, `b.h`, `c1.h`, `c2.h`. Role: regression for anonymous type identity. Risk: content lives in inputs; this TU only triggers use sites.
