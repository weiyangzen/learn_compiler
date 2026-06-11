# Research: sources/llvm-project/clang/test/SemaCXX/crash-lambda-weak-attr.cpp

Source group: `group-006067-3cd8692bf53d`
Grouped report: `Docs/researches/groups/group-006067-3cd8692bf53d_research.md`

## `sources/llvm-project/clang/test/SemaCXX/crash-lambda-weak-attr.cpp`
Purpose: regression that comparing a pointer to a weak member function inside a lambda constant expression does not crash and correctly rejects constant evaluation. Important detail is the runtime-only note for comparison against `[[gnu::weak]]` member `Weak::weak_method`. Integration role is constant evaluator handling of weak symbols.
