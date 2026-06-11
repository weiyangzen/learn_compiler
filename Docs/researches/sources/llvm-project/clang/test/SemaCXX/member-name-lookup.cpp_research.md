# Research: sources/llvm-project/clang/test/SemaCXX/member-name-lookup.cpp

Source group: `group-006074-511779539651`
Grouped report: `Docs/researches/groups/group-006074-511779539651_research.md`

## `sources/llvm-project/clang/test/SemaCXX/member-name-lookup.cpp`
- `Purpose / integration`: Tests ambiguous member name lookup through multiple inheritance, including member types, enums, static/non-static members, and differences with virtual inheritance.
- `Key points`: `D` shows ambiguity from duplicate `A` subobjects; `D2` shows virtual inheritance removing some ambiguity; later `UsesAmbigMemberType` and `X0::Inner::m = n` cover member types and injected names. Good study material for how lookup result sets merge across bases.
