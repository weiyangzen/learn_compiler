# Research: sources/llvm-project/clang/test/Templight/templight-default-arg-inst.cpp

Source group: `group-006096-c10e9f7e65af`
Grouped report: `Docs/researches/groups/group-006096-c10e9f7e65af_research.md`

## `sources/llvm-project/clang/test/Templight/templight-default-arg-inst.cpp`
Purpose: checks Templight events for default template argument instantiation/checking on a class template. `A<T, U=T>` and `A<int> a` should emit default-arg events plus instantiation and memoization records. Study note: this separates “checking” from “instantiation” in the trace.
