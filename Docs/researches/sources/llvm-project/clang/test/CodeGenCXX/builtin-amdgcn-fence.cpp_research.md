# Research: sources/llvm-project/clang/test/CodeGenCXX/builtin-amdgcn-fence.cpp

Source group: `group-005781-cd8444ecdb84`
Grouped report: `Docs/researches/groups/group-005781-cd8444ecdb84_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/builtin-amdgcn-fence.cpp`
Tests `__builtin_amdgcn_fence` lowering for scope strings and memory-region qualifiers. `test_memory_fence_success`, `test_local/global/image`, and `test_mixed` check plain `fence` instructions, target-dependent syncscope remapping for SPIR-V, and `!mmra` metadata encodings like `!"amdgpu-synchronize-as", !"local"` and combined region lists. Integration role is fence builtin contract between Clang frontend and AMDGPU/SPIR-V backends; risk is metadata ordering/deduplication and scope-name translation.
