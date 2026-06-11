# Research: sources/llvm-project/clang/test/CodeGenCXX/type-cache-2.cpp

Source group: `group-005795-38818f3b06b9`
Grouped report: `Docs/researches/groups/group-005795-38818f3b06b9_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/type-cache-2.cpp`
MSVC-type-cache regression where a braced temporary `z{}` is passed to a static member function. The check is simply that the call to `z::dc(z)` is generated correctly; this protects against stale cached LLVM type state in MS ABI lowering.
