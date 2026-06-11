# Research: sources/llvm-project/clang/test/DebugInfo/CXX/vtable-optzn.cpp

Source group: `group-005801-3e2dfa436307`
Grouped report: `Docs/researches/groups/group-005801-3e2dfa436307_research.md`

## `sources/llvm-project/clang/test/DebugInfo/CXX/vtable-optzn.cpp`
Checks that the old “emit full class debug info only in the module owning the vtable” optimization is disabled by default on Darwin and FreeBSD, so member `lost` is still present. This is a platform-policy guard more than a type-layout test.
