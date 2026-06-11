# Research: sources/llvm-project/clang/test/Analysis/Checkers/WebKit/ref-countable-default-arg-nullptr.cpp

Source group: `group-005034-1e2ff6045271`
Grouped report: `Docs/researches/groups/group-005034-1e2ff6045271_research.md`

## `sources/llvm-project/clang/test/Analysis/Checkers/WebKit/ref-countable-default-arg-nullptr.cpp`
Purpose: default-argument coverage for counted call-arg checking, distinguishing `nullptr` defaults from unsafe raw defaults.  
Key symbols/deps: `Obj::get`, `Obj::create`, `someFunction`, `otherFunction`, `anotherFunction`; study note is that the warning can attach to the declaration supplying the default, not only call sites.
