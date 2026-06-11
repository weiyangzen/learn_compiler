# Research: sources/llvm-project/clang/test/Templight/templight-one-instantiation.cpp

Source group: `group-006096-c10e9f7e65af`
Grouped report: `Docs/researches/groups/group-006096-c10e9f7e65af_research.md`

## `sources/llvm-project/clang/test/Templight/templight-one-instantiation.cpp`
Purpose: one-shot baseline Templight test for a single class template instantiation. `foo<int> x` should emit exactly one begin/end `TemplateInstantiation` pair. Integration role is sanity-checking the trace backend.
