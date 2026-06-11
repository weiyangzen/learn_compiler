# Research: sources/llvm-project/clang/test/CodeGenCXX/ubsan-nullability-arg.cpp

Source group: `group-005796-cf5e6752faae`
Grouped report: `Docs/researches/groups/group-005796-cf5e6752faae_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/ubsan-nullability-arg.cpp`
This file covers `_Nonnull` argument checks for C++ member pointers across Itanium and MSVC ABIs. `method_ptr::test1` checks method-pointer nullability, while `data_ptr::test1` checks data-member pointers using the ABI-specific null sentinel (`-1` for data member pointers). Integration role is ABI-aware sanitizer lowering for non-plain-pointer types.
