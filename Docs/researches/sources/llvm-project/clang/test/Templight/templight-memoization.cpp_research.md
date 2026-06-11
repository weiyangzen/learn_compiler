# Research: sources/llvm-project/clang/test/Templight/templight-memoization.cpp

Source group: `group-006096-c10e9f7e65af`
Grouped report: `Docs/researches/groups/group-006096-c10e9f7e65af_research.md`

## `sources/llvm-project/clang/test/Templight/templight-memoization.cpp`
Purpose: confirms a second use of the same class template specialization is reported as `Memoization` after an initial `TemplateInstantiation`. `foo<int> x` then `foo<int> y` are the whole signal. Study note: good minimal example of cache-hit tracing.
