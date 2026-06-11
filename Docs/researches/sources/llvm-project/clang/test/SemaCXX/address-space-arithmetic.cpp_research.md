# Research: sources/llvm-project/clang/test/SemaCXX/address-space-arithmetic.cpp

Source group: `group-006062-193b181b3432`
Grouped report: `Docs/researches/groups/group-006062-193b181b3432_research.md`

## `sources/llvm-project/clang/test/SemaCXX/address-space-arithmetic.cpp`
Purpose: verifies that pointer arithmetic/subtraction across non-overlapping OpenCL address spaces is rejected. The only symbols are `foo`, `__attribute__((opencl_private))`, and `__attribute__((opencl_local))`, making the dependency the target-independent address-space type system. Integration role is Sema expression checking for pointer arithmetic; risk is accidental relaxation of cross-address-space aliasing rules.
