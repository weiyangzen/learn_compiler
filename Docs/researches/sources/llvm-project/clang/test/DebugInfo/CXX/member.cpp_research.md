# Research: sources/llvm-project/clang/test/DebugInfo/CXX/member.cpp

Source group: `group-005801-3e2dfa436307`
Grouped report: `Docs/researches/groups/group-005801-3e2dfa436307_research.md`

## `sources/llvm-project/clang/test/DebugInfo/CXX/member.cpp`
A minimal asm-level check that a public data member emits `DW_ACCESS_public`. It relies on textual assembly/grep rather than IR metadata, so its integration role is verifying final DWARF access flags survive past IR.
