# Research: sources/llvm-project/clang/test/CodeGenCXX/devirtualize-dtor-final.cpp

Source group: `group-005784-ff3c0defd29d`
Grouped report: `Docs/researches/groups/group-005784-ff3c0defd29d_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/devirtualize-dtor-final.cpp`
Purpose: ensures deletes on `final` or `final`-destructor classes devirtualize to direct destructor calls when legal, but not for pure virtual final destructors. Important symbols are `Test1::A/B/C/D` and functions `foo`, `foo2`, `evil`; checks distinguish direct `D1` calls from preserved virtual dispatch. Risk: the legality hinges on class finality and pure-virtual semantics.
