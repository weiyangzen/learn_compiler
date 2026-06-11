# Research: sources/llvm-project/clang/test/SemaTemplate/concepts-GH53354.cpp

Source group: `group-006092-20ff56c6bfdc`
Grouped report: `Docs/researches/groups/group-006092-20ff56c6bfdc_research.md`

## `sources/llvm-project/clang/test/SemaTemplate/concepts-GH53354.cpp`
No-diagnostics concepts regression where a concept references a dependent template-template member `T::template value_types`, and a constrained primary plus constrained partial specialization of `A` coexist. The point is that `C1<T>` remains a valid constraint expression and the partial specialization `A<T>` is accepted. Integration role is requires-expression parsing and constraint-based partial specialization matching.
