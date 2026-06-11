# Research: sources/llvm-project/clang/test/Index/move-assignment-operator.cpp

Source group: `group-005830-76f4619c8f1c`
Grouped report: `Docs/researches/groups/group-005830-76f4619c8f1c_research.md`

## `sources/llvm-project/clang/test/Index/move-assignment-operator.cpp`
Semantic-classification test for move-assignment detection. `Foo` defines true move-assignment overloads plus near misses (templated, wrong parameter types, by-value copy-assignment), and templated `Bar<T>` repeats valid move-assignment forms. Integration uses `-test-print-type --std=c++11` to verify which methods get the `(move-assignment operator)` label versus ordinary method or copy-assignment labels.
