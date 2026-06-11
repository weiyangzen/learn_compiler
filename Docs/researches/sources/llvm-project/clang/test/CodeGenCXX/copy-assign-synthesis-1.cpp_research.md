# Research: sources/llvm-project/clang/test/CodeGenCXX/copy-assign-synthesis-1.cpp

Source group: `group-005783-a6722e084f10`
Grouped report: `Docs/researches/groups/group-005783-a6722e084f10_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/copy-assign-synthesis-1.cpp`
Checks explicit and synthesized copy assignment through bases, unions, and multidimensional arrays, with chained assignment returning a reference. Important symbols are `B`, `M`, `N`, `Q`, `X`, and globals `srcX/dstX/dstY`; the risk is wrong recursive assignment ordering or wrong return type/linkage for synthesized operators.
