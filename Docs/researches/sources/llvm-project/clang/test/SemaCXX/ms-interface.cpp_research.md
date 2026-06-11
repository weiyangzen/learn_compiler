# Research: sources/llvm-project/clang/test/SemaCXX/ms-interface.cpp

Source group: `group-006074-511779539651`
Grouped report: `Docs/researches/groups/group-006074-511779539651_research.md`

## `sources/llvm-project/clang/test/SemaCXX/ms-interface.cpp`
- `Purpose / integration`: Major semantic test for `__interface`: forbidden constructors/destructors/operators/data members/access sections, inheritance restrictions, and interaction with COM-like structs / properties.
- `Key points`: `I1`..`I6` check permitted members and invalid bases; later COM-style `IUnknown`/`IFaceStruct`/`IFaceInheritsStruct` cases verify which UUID/property-bearing structs still are not considered interface classes. This is the main rulebook for `__interface` semantics in Clang.
