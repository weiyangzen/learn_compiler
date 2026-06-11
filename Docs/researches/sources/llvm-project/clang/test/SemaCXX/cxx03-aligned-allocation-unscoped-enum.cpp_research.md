# Research: sources/llvm-project/clang/test/SemaCXX/cxx03-aligned-allocation-unscoped-enum.cpp

Source group: `group-006068-51d1137cd58a`
Grouped report: `Docs/researches/groups/group-006068-51d1137cd58a_research.md`

## `sources/llvm-project/clang/test/SemaCXX/cxx03-aligned-allocation-unscoped-enum.cpp`
Purpose: ABI/codegen regression for C++03 aligned allocation support with an unscoped `std::align_val_t`. Important setup: `-std=c++03`, `-faligned-allocation`, Linux x86_64 triple, and `FileCheck` on emitted LLVM IR. Dependencies include builtin traits `__is_same` / `__underlying_type` and delete-expression lowering. Integration role: ensures Clang does not confuse `align_val_t` with the sized-deallocation overload and still emits plain `operator delete(void*)` for `delete p`. Risk/study note: this is binary-tooling relevant because overload selection changes mangled operator names and runtime ABI expectations.
