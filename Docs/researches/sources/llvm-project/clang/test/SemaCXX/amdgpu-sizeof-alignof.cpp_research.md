# Research: sources/llvm-project/clang/test/SemaCXX/amdgpu-sizeof-alignof.cpp

Source group: `group-006062-193b181b3432`
Grouped report: `Docs/researches/groups/group-006062-193b181b3432_research.md`

## `sources/llvm-project/clang/test/SemaCXX/amdgpu-sizeof-alignof.cpp`
Purpose: locks down scalar and pointer sizes/alignments for the `amdgcn---amdgiz` triple, including address-space-specific pointers. Important symbols are `global_ptr_t`, `constant_ptr_t`, `local_ptr_t`, and `private_ptr_t`, showing 8-byte generic/global/constant pointers versus 4-byte local/private. Integration role is target data-layout visibility at Sema/constexpr level.
