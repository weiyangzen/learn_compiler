# Research: sources/llvm-project/clang/test/Analysis/Checkers/WebKit/call-args-protected-return-value.cpp

Source group: `group-005034-1e2ff6045271`
Grouped report: `Docs/researches/groups/group-005034-1e2ff6045271_research.md`

## `sources/llvm-project/clang/test/Analysis/Checkers/WebKit/call-args-protected-return-value.cpp`
Purpose: counted analogue of the checked-return-value test, expecting no diagnostics when a protected `RefPtr` return is dereferenced into another call.  
Key symbols/deps: `RefPtr<Object>`, `RefPtr<RefCounted>`, `obj->someFunction(*protectedTargetObject())`; this guards against false positives in common WebKit protection idioms.
