# Research: sources/llvm-project/clang/test/SemaCXX/ref-init-ambiguous.cpp

Source group: `group-006076-001b9188e3a2`
Grouped report: `Docs/researches/groups/group-006076-001b9188e3a2_research.md`

## `sources/llvm-project/clang/test/SemaCXX/ref-init-ambiguous.cpp`
Tests ambiguous reference initialization via multiple conversion operators and CWG2352 qualification-ordering behavior. Core symbols are `A::operator E2&`, `B::operator E2&`, derived `C`, and the overload sets `f`, `g`, `h1`, `h2` in namespace `CWG2352`. Integration role is overload resolution and reference binding ranking; risk lies in subtle standard defect-report behavior that can change ambiguity outcomes.
