# Research: sources/llvm-project/clang/test/Templight/templight-nested-template-instantiation.cpp

Source group: `group-006096-c10e9f7e65af`
Grouped report: `Docs/researches/groups/group-006096-c10e9f7e65af_research.md`

## `sources/llvm-project/clang/test/Templight/templight-nested-template-instantiation.cpp`
Purpose: similar to the previous file but focused on nested base-class instantiations rather than value recursion. `foo<N> : foo<N-1>` and `foo<2> x` verify begin/end nesting and memoization of the base specialization `foo<0>`. Study note: this is inheritance-driven template instantiation tracing.
