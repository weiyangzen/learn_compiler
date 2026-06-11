# Research: sources/llvm-project/clang/test/SemaCXX/member-pointer-size.cpp

Source group: `group-006074-511779539651`
Grouped report: `Docs/researches/groups/group-006074-511779539651_research.md`

## `sources/llvm-project/clang/test/SemaCXX/member-pointer-size.cpp`
- `Purpose / integration`: Simple ABI sanity check for generic member-pointer sizes on non-MS targets.
- `Key points`: For incomplete `struct A`, `sizeof(int A::*) == sizeof(ptrdiff_t)` and member-function pointers are twice that. It guards target ABI assumptions at a coarse level.
