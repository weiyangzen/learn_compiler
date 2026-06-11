# Research: sources/llvm-project/clang/test/Analysis/temporaries-callback-order.cpp

Source group: `group-005048-01612712b5eb`
Grouped report: `Docs/researches/groups/group-005048-01612712b5eb_research.md`

## `sources/llvm-project/clang/test/Analysis/temporaries-callback-order.cpp`
Purpose: callback-order test for `debug.AnalysisOrder` with `Bind` and `RegionChanges` enabled. `seeIfCheckBindWorks()` should emit `Bind` then `RegionChanges`, while `Sub().m()` should only trigger the temporary-object region change. Integration role: validates checker callback sequencing around temporary construction/zero-init. Risk is spurious bind callbacks for temporary-related operations.
