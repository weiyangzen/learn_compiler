# Research: sources/llvm-project/clang/test/DebugInfo/CXX/callsite-derived.cpp

Source group: `group-005800-ba74eadfb13d`
Grouped report: `Docs/researches/groups/group-005800-ba74eadfb13d_research.md`

## `sources/llvm-project/clang/test/DebugInfo/CXX/callsite-derived.cpp`
Purpose: validates `!call_target` on virtual calls through a derived object while ensuring static calls do not get it. Key symbols are `CBase::f1/f3`, `CDerived::f1`, overloads of `foo`, and `main`. Integration role: call-target selection for overridden virtual methods.
