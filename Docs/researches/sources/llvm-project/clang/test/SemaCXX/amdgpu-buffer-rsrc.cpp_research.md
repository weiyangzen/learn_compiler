# Research: sources/llvm-project/clang/test/SemaCXX/amdgpu-buffer-rsrc.cpp

Source group: `group-006062-193b181b3432`
Grouped report: `Docs/researches/groups/group-006062-193b181b3432_research.md`

## `sources/llvm-project/clang/test/SemaCXX/amdgpu-buffer-rsrc.cpp`
Purpose: same pattern for `__amdgpu_buffer_rsrc_t`. The test ensures the resource type is non-convertible to/from integers and pointers and has size/alignment `(16,16)`. Integration role is AMDGPU ABI/builtin resource typing; study note: alignment differs from barrier type, so both files matter.
