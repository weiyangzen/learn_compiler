# Research: sources/llvm-project/clang/test/Modules/prune-non-affecting-module-map-repeated-textual.cpp

Source group: `group-005840-918161e66a14`
Grouped report: `Docs/researches/groups/group-005840-918161e66a14_research.md`

## `sources/llvm-project/clang/test/Modules/prune-non-affecting-module-map-repeated-textual.cpp`
Purpose: source-location-space regression ensuring repeated textual-only module map usage does not duplicate SLoc entries across module chains. Important files are `base.map`, `mixed.map`, modules `mod1..mod4`, and `#pragma clang __debug sloc_usage` assertions that `base.map` and `mixed.map` appear once. Integration role is memory/scalability optimization for large module graphs with textual headers.
