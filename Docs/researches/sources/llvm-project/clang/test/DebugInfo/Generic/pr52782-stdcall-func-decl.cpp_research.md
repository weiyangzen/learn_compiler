# Research: sources/llvm-project/clang/test/DebugInfo/Generic/pr52782-stdcall-func-decl.cpp

Source group: `group-005802-9949ec4eac10`
Grouped report: `Docs/researches/groups/group-005802-9949ec4eac10_research.md`

## `sources/llvm-project/clang/test/DebugInfo/Generic/pr52782-stdcall-func-decl.cpp`
Purpose: regression for mangled linkage names on `__stdcall` member declarations in debug info. Important symbols are class `nsICanvasRenderingContextInternal` and method `InitializeWithDrawTarget`. Integration is Windows/GNU mangling exposed through `DISubprogram(linkageName:)`; risk is ABI-specific spelling changes.
