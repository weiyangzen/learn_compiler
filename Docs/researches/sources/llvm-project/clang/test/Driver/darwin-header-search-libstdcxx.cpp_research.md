# Research: sources/llvm-project/clang/test/Driver/darwin-header-search-libstdcxx.cpp

Source group: `group-005808-5c9bf688d676`
Grouped report: `Docs/researches/groups/group-005808-5c9bf688d676_research.md`

## `sources/llvm-project/clang/test/Driver/darwin-header-search-libstdcxx.cpp`
Purpose: verifies Darwin libstdc++ header discovery for multiple arch families. Important checks cover versioned include layouts (`4.2.1`, `4.0.0`), arch subdirs, and the warning emitted when headers are absent while ensuring no warning for `-stdlib=libc++` or `platform`. Dependencies: FileCheck plus SDK fixtures. Role: legacy standard library compatibility guard; risk is stale filesystem-layout assumptions. Study: note how simulator/device arch triples map into include subpaths.
