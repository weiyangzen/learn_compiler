# Research: sources/llvm-project/clang/test/Analysis/analysis-after-multiple-dtors.cpp

Source group: `group-005036-08adae152795`
Grouped report: `Docs/researches/groups/group-005036-08adae152795_research.md`

## `sources/llvm-project/clang/test/Analysis/analysis-after-multiple-dtors.cpp`
Purpose: regression for an exploded-graph loop caused by multiple destructor invocations, which used to stop later analysis. Key symbols/config: local struct `a` containing `Test b, c` inside `foo()`, then `main()` checks uninitialized read of `x`. Integration role: ensures destructor modeling does not poison subsequent functions in the TU. Risk/study note: this is a stability/liveness test more than a destructor correctness test.
