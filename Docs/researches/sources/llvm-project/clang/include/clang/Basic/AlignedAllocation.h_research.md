# Research: sources/llvm-project/clang/include/clang/Basic/AlignedAllocation.h

Source group: `group-004780-3e9aae8d58af`
Grouped report: `Docs/researches/groups/group-004780-3e9aae8d58af_research.md`

## `sources/llvm-project/clang/include/clang/Basic/AlignedAllocation.h`
- Purpose: encodes minimum OS version support for C++17 aligned allocation functions.
- Important symbols/configuration: `alignedAllocMinVersion(llvm::Triple::OSType)` maps Darwin/macOS/iOS/tvOS/watchOS/zOS to version tuples and uses `llvm_unreachable` for unsupported OS enums.
- Dependencies/integration: depends on LLVM `Triple`, `VersionTuple`, and error handling; likely used in semantic/runtime availability checks for aligned `operator new/delete`. Risks/study notes: the switch is intentionally exhaustive for supported Apple/zOS cases only, so new OS enumerators require maintenance or they hit `llvm_unreachable`.
