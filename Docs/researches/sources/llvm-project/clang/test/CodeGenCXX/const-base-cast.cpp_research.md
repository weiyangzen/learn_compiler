# Research: sources/llvm-project/clang/test/CodeGenCXX/const-base-cast.cpp

Source group: `group-005783-a6722e084f10`
Grouped report: `Docs/researches/groups/group-005783-a6722e084f10_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/const-base-cast.cpp`
Checks constant folding of a base-subobject pointer adjustment through `C : A, B` using the experimental constant interpreter. The only observable symbol is global `x`; the risk is incorrect offset computation in constexpr-style pointer arithmetic for multiple inheritance.
