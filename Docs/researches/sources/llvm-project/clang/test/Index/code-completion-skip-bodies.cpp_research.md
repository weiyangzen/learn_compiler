# Research: sources/llvm-project/clang/test/Index/code-completion-skip-bodies.cpp

Source group: `group-005828-5f9dc09c79ab`
Grouped report: `Docs/researches/groups/group-005828-5f9dc09c79ab_research.md`

## `sources/llvm-project/clang/test/Index/code-completion-skip-bodies.cpp`
Code-completion regression showing function bodies are skipped during completion: error from `undeclared1` in a skipped body should not appear, while `undeclared2` in the active function still does. Important symbol is field `S::x`, which must remain completable.
