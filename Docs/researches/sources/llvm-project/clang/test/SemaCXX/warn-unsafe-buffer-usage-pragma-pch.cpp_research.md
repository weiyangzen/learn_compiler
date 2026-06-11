# Research: sources/llvm-project/clang/test/SemaCXX/warn-unsafe-buffer-usage-pragma-pch.cpp

Source group: `group-006085-b95e6bbab439`
Grouped report: `Docs/researches/groups/group-006085-b95e6bbab439_research.md`

## `sources/llvm-project/clang/test/SemaCXX/warn-unsafe-buffer-usage-pragma-pch.cpp`
Regression for unsafe-buffer pragma handling when code is preincluded directly or via PCH. The self-header pattern defines `a(int*)` once and then reuses it from a consumer TU, checking warning location stability and that opt-out regions survive serialization. This is diagnostic-state/PCH integration coverage.
