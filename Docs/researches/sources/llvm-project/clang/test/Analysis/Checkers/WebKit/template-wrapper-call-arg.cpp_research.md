# Research: sources/llvm-project/clang/test/Analysis/Checkers/WebKit/template-wrapper-call-arg.cpp

Source group: `group-005034-1e2ff6045271`
Grouped report: `Docs/researches/groups/group-005034-1e2ff6045271_research.md`

## `sources/llvm-project/clang/test/Analysis/Checkers/WebKit/template-wrapper-call-arg.cpp`
Purpose: no-diagnostic test for wrapper templates returning `Ref<Obj>` and immediate protected member use.  
Key symbols/deps: `Wrapper<Ref<Obj>>::obj`, `wrapper.obj()->someFunction()`; study note is the checker must preserve protection through template return types and rvalue wrappers.
