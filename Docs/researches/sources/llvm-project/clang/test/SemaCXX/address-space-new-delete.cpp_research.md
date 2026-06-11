# Research: sources/llvm-project/clang/test/SemaCXX/address-space-new-delete.cpp

Source group: `group-006062-193b181b3432`
Grouped report: `Docs/researches/groups/group-006062-193b181b3432_research.md`

## `sources/llvm-project/clang/test/SemaCXX/address-space-new-delete.cpp`
Purpose: rejects `new`/`delete` on OpenCL local-address-space objects in C++17. `LocalInt` is the sole test vehicle, and the dependency is OpenCL-style `opencl_local` type qualification. Integration role is Sema allocation/deallocation restrictions; risk is backend-oriented address-space support accidentally bypassing front-end operator checks.
