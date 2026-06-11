# Research: sources/llvm-project/clang/test/CodeGenCXX/thunks.cpp

Source group: `group-005795-38818f3b06b9`
Grouped report: `Docs/researches/groups/group-005795-38818f3b06b9_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/thunks.cpp`
Primary thunk test matrix covering non-virtual, virtual, covariant-return, variadic, cloned vs musttail thunks, visibility, linkage, debug-info cleanliness, Itanium vs MS ABI, and optimized vs nonoptimized emission. The important symbols are the mangled thunk names (`_ZTh...`, `_ZTc...`, `_ZTv...`) and the checks for precise pointer adjustments and return adjustments. This is central ABI/test infrastructure for any change to thunk generation.
