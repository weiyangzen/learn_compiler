# Research: sources/llvm-project/clang/test/SemaCXX/lookup-template-name-extern-CXX.cpp

Source group: `group-006074-511779539651`
Grouped report: `Docs/researches/groups/group-006074-511779539651_research.md`

## `sources/llvm-project/clang/test/SemaCXX/lookup-template-name-extern-CXX.cpp`
- `Purpose / integration`: Crash regression for lookup through the transparent declaration context of `extern "C++"` when deducing a class template without arguments.
- `Key points`: `template<class T> class X {};` inside linkage spec must still participate in CTAD notes; `X x;` should fail with deduction-guide diagnostics, not crash. The dependency is template-name lookup across transparent contexts.
