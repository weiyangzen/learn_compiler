# Research: sources/llvm-project/clang/test/CodeCompletion/cpp23-explicit-object.cpp

Source group: `group-005101-b4af24102200`
Grouped report: `Docs/researches/groups/group-005101-b4af24102200_research.md`

## `sources/llvm-project/clang/test/CodeCompletion/cpp23-explicit-object.cpp`
Large C++23 explicit-object-parameter completion suite. It covers member listing via explicit `this`, overload display for method pointers/calls, suppression of implicit member lookup without `self`, const/ref-qualified availability filtering, and known incorrect behavior noted in TODO comments around `(&A::foo)`.
