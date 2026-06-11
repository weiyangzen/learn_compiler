# Research: sources/llvm-project/clang/test/SemaCXX/member-pointer-ms.cpp

Source group: `group-006074-511779539651`
Grouped report: `Docs/researches/groups/group-006074-511779539651_research.md`

## `sources/llvm-project/clang/test/SemaCXX/member-pointer-ms.cpp`
- `Purpose / integration`: ABI-heavy Microsoft-member-pointer representation test, covering sizes/alignment for single/multiple/virtual/unspecified inheritance, forward declarations, templates, pragmas, and attributes.
- `Key points`: `VMB` / `VMV` macros set expected constants; `static_assert`s cover complete/incomplete records and templated records; later cases check inheritance-model attributes, `#pragma pointers_to_members`, reinterpret-cast rejection, and declaration merging. This is one of the main ABI conformance tests for MS member-pointer layout.
