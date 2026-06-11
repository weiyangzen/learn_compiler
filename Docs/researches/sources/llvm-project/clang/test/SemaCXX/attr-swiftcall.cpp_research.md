# Research: sources/llvm-project/clang/test/SemaCXX/attr-swiftcall.cpp

Source group: `group-006063-8554e8880875`
Grouped report: `Docs/researches/groups/group-006063-8554e8880875_research.md`

## `sources/llvm-project/clang/test/SemaCXX/attr-swiftcall.cpp`
Purpose: target-specific semantic coverage for `swiftcall`/`swiftasynccall` and related parameter attributes (`swift_indirect_result`, `swift_error_result`, `swift_context`, `swift_async_context`). Integration role is ABI-heavy calling-convention enforcement on Darwin x86_64; main risks are parameter ordering/type constraints and incompatibility with variadics/other CCs.
