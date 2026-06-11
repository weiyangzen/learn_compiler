# Research: sources/llvm-project/clang/test/Modules/cxx20-disable.cpp

Source group: `group-005838-576aa98aeaf5`
Grouped report: `Docs/researches/groups/group-005838-576aa98aeaf5_research.md`

## `sources/llvm-project/clang/test/Modules/cxx20-disable.cpp`
Purpose: confirms C++20 module syntax is rejected under `-fno-cxx-modules`. Role: feature-toggle regression. Risk: expected diagnostics are parser fallback messages, not polished module-specific text.
