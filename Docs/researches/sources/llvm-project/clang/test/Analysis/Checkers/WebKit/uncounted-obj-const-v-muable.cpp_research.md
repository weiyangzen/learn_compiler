# Research: sources/llvm-project/clang/test/Analysis/Checkers/WebKit/uncounted-obj-const-v-muable.cpp

Source group: `group-005034-1e2ff6045271`
Grouped report: `Docs/researches/groups/group-005034-1e2ff6045271_research.md`

## `sources/llvm-project/clang/test/Analysis/Checkers/WebKit/uncounted-obj-const-v-muable.cpp`
Purpose: const-vs-mutable member-call test showing that even `const` methods on an uncounted object may warn.  
Key symbols/deps: `Object::constFunc`, `Object::mutableFunc`, `Caller::m_obj`; study note is that this checker is not simply about C++ constness, but about lifetime safety of the `this` argument.
