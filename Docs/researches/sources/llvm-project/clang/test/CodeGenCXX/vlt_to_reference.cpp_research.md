# Research: sources/llvm-project/clang/test/CodeGenCXX/vlt_to_reference.cpp

Source group: `group-005796-cf5e6752faae`
Grouped report: `Docs/researches/groups/group-005796-cf5e6752faae_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/vlt_to_reference.cpp`
This is a small codegen sanity test for passing a reference to a pointer-to-pointer (`dyn_array **&`) and indexing a flexible-array-member-like tail `data[]`. `main()` forwards `d` into `foo`; the check only ensures the call/return path is emitted correctly.
