# Research: sources/llvm-project/clang/test/CodeGenCXX/rtti-fundamental.cpp

Source group: `group-005794-ac6c95118eb8`
Grouped report: `Docs/researches/groups/group-005794-ac6c95118eb8_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/rtti-fundamental.cpp`
Ensures Darwin emits RTTI descriptors for fundamental types and related pointer/const-pointer forms, with visibility tracked under default and hidden compilation. The important globals are `_ZTI*` and `_ZTIP*`; this is foundational ABI coverage for `typeid` on builtins.
