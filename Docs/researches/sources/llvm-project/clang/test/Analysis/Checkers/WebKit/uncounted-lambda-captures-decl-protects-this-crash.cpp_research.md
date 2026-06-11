# Research: sources/llvm-project/clang/test/Analysis/Checkers/WebKit/uncounted-lambda-captures-decl-protects-this-crash.cpp

Source group: `group-005034-1e2ff6045271`
Grouped report: `Docs/researches/groups/group-005034-1e2ff6045271_research.md`

## `sources/llvm-project/clang/test/Analysis/Checkers/WebKit/uncounted-lambda-captures-decl-protects-this-crash.cpp`
Purpose: regression for nested lambda capture analysis where other declaration-side captures coexist with unsafe `this` capture.  
Key symbols/deps: `bar([this](auto baz) { ... bar([this, foo = *baz, foo2 = !baz](...) { ... }); })`; study note is that complex init-captures should not hide raw `this` warnings.
