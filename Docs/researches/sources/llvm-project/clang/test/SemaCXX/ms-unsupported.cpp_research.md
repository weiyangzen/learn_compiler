# Research: sources/llvm-project/clang/test/SemaCXX/ms-unsupported.cpp

Source group: `group-006074-511779539651`
Grouped report: `Docs/researches/groups/group-006074-511779539651_research.md`

## `sources/llvm-project/clang/test/SemaCXX/ms-unsupported.cpp`
- `Purpose / integration`: Confirms `__declspec(novtable)` is ignored with warning on MinGW/Itanium ABI targets.
- `Key points`: Single class declaration expects unsupported-attribute warning. Small target-specific policy test.
