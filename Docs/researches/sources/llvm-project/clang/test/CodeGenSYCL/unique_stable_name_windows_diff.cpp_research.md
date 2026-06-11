# Research: sources/llvm-project/clang/test/CodeGenSYCL/unique_stable_name_windows_diff.cpp

Source group: `group-005799-32cd21387a54`
Grouped report: `Docs/researches/groups/group-005799-32cd21387a54_research.md`

## `sources/llvm-project/clang/test/CodeGenSYCL/unique_stable_name_windows_diff.cpp`
- Purpose: Ensures host/device builds with Windows auxiliary triple produce identical stable names for kernel lambdas.
- Important symbols/config: `kernel`, `kernel2`, `kernel3`, `kernel<class K4>(lambda4)`; checks three specific `_ZTSZ4main...` strings under host and device, differing only by storage AS decoration.
- Dependencies/integration/risk: Important for host/device agreement in offload lookup. Risk is ABI mismatch if host and device mangle the same closure differently.
