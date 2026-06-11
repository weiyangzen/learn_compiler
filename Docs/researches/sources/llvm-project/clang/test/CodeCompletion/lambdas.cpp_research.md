# Research: sources/llvm-project/clang/test/CodeCompletion/lambdas.cpp

Source group: `group-005101-b4af24102200`
Grouped report: `Docs/researches/groups/group-005101-b4af24102200_research.md`

## `sources/llvm-project/clang/test/CodeCompletion/lambdas.cpp`
Pattern-completion test for generating lambda skeletons from function-wrapper types such as `function<void(int,double)>` and `unique_function<void()>`. It also checks member-call signatures of ordinary and generic lambdas, so it covers both insertion patterns and callable-object completion rendering.
