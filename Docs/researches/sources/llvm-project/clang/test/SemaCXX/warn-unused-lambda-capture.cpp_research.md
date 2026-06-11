# Research: sources/llvm-project/clang/test/SemaCXX/warn-unused-lambda-capture.cpp

Source group: `group-006085-b95e6bbab439`
Grouped report: `Docs/researches/groups/group-006085-b95e6bbab439_research.md`

## `sources/llvm-project/clang/test/SemaCXX/warn-unused-lambda-capture.cpp`
Comprehensive `-Wunused-lambda-capture` coverage: explicit/implicit captures, init-captures, trivial vs nontrivial objects, `this` and `*this`, generic lambdas, nested lambdas, templates, and VLA captures. The diagnostic intentionally distinguishes “capture is not used” from “not required to be captured” in unevaluated or constant-expression-only uses. Integration role is capture-necessity analysis.
