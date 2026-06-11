# Research: sources/llvm-project/clang/test/Analysis/symbol-reaper.cpp

Source group: `group-005048-01612712b5eb`
Grouped report: `Docs/researches/groups/group-005048-01612712b5eb_research.md`

## `sources/llvm-project/clang/test/Analysis/symbol-reaper.cpp`
Purpose: C++-side liveness regression for dead parent regions with live subregions still referenced in the environment. `A::foo()` stores `(x != 0)` into a global, and `test_A/test_B` ensure `a.x` / `b.a.x` remain alive through the call, then die afterward. Integration role: validates region-pruning across method calls and nested aggregate subregions. Study note: the file also exposes a limitation in analyzer expression-eval visibility inside callees, acknowledged by the FIXME.
