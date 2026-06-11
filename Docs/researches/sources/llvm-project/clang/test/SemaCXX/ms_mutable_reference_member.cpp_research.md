# Research: sources/llvm-project/clang/test/SemaCXX/ms_mutable_reference_member.cpp

Source group: `group-006074-511779539651`
Grouped report: `Docs/researches/groups/group-006074-511779539651_research.md`

## `sources/llvm-project/clang/test/SemaCXX/ms_mutable_reference_member.cpp`
- `Purpose / integration`: Microsoft-extension warning test for `mutable` applied to a reference member.
- `Key points`: `S::a` is `mutable int&` and warns, but subsequent mutation through `const S` is accepted. This pins Clang’s MS-compatibility surface for non-standard reference mutability.
