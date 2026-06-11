# Research: sources/llvm-project/clang/test/SemaCXX/microsoft-dtor-lookup-cxx11.cpp

Source group: `group-006074-511779539651`
Grouped report: `Docs/researches/groups/group-006074-511779539651_research.md`

## `sources/llvm-project/clang/test/SemaCXX/microsoft-dtor-lookup-cxx11.cpp`
- `Purpose / integration`: Tests MS ABI destructor/operator-delete lookup rules when a virtual destructor is deleted or implicitly deleted due to ambiguous deletes.
- `Key points`: `S` has deleted virtual dtor plus overloaded placement deletes; `T` has ambiguous member `operator delete` candidates causing the virtual dtor to be implicitly deleted. Study note: the emphasis is on constructor/destructor formation side effects under MS rules.
