# Research: sources/llvm-project/clang/test/SemaCXX/member-class-11.cpp

Source group: `group-006074-511779539651`
Grouped report: `Docs/researches/groups/group-006074-511779539651_research.md`

## `sources/llvm-project/clang/test/SemaCXX/member-class-11.cpp`
- `Purpose / integration`: Exercises destructor naming rules for nested/member classes, friend destructors, template-dependent destructor friend declarations, and out-of-line nested destructor definitions.
- `Key points`: `rdar9677163` rejects qualified nested destructor spelling inside the class; `GH56772` checks destructor names must match the enclosing class, friend destructor declarations on dependent names, and instantiation pitfalls; `Q::S::~S()` demonstrates valid out-of-line nested destructor definition. Risk area is parser + semantic agreement on destructor declarator naming.
