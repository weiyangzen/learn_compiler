# Research: sources/llvm-project/clang/test/Analysis/Checkers/WebKit/ref-allowing-partially-destroyed.cpp

Source group: `group-005034-1e2ff6045271`
Grouped report: `Docs/researches/groups/group-005034-1e2ff6045271_research.md`

## `sources/llvm-project/clang/test/Analysis/Checkers/WebKit/ref-allowing-partially-destroyed.cpp`
Purpose: negative test ensuring partially-destroyed-safe wrappers are accepted by `UncountedCallArgsChecker`.  
Key symbols/deps: local `RefAllowingPartiallyDestroyed` and `RefPtrAllowingPartiallyDestroyed` wrappers, `object1()->someFunction()`, `object2()->someFunction()`; integration role is allowlist/trait coverage for alternate smart-pointer shapes.
