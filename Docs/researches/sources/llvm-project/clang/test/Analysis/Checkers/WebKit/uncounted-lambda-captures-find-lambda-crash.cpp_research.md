# Research: sources/llvm-project/clang/test/Analysis/Checkers/WebKit/uncounted-lambda-captures-find-lambda-crash.cpp

Source group: `group-005034-1e2ff6045271`
Grouped report: `Docs/researches/groups/group-005034-1e2ff6045271_research.md`

## `sources/llvm-project/clang/test/Analysis/Checkers/WebKit/uncounted-lambda-captures-find-lambda-crash.cpp`
Purpose: crash-only regression ensuring ordinary temporary construction does not confuse the lambda-finding logic.  
Key symbols/deps: `Foo` with non-trivial destructor, `bar(Foo(x, y))`; no checker semantics are exercised beyond stability.
