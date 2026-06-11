# Research: sources/llvm-project/clang/test/Analysis/Checkers/WebKit/call-args-checked-return-value.cpp

Source group: `group-005034-1e2ff6045271`
Grouped report: `Docs/researches/groups/group-005034-1e2ff6045271_research.md`

## `sources/llvm-project/clang/test/Analysis/Checkers/WebKit/call-args-checked-return-value.cpp`
Purpose: negative test showing checked/protected return values can safely feed another call without diagnostics.  
Key symbols/deps: `RefPtr<Object> object()`, `RefPtr<Checkable> protectedTargetObject()`, `obj->someFunction(*protectedTargetObject())`; this is a regression guard for temporary `RefPtr` protection through an `if (RefPtr obj = ...)` initializer.
