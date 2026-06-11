# Research: sources/llvm-project/clang/test/Sema/builtin-amdgcn-atomic-inc-dec-failure.cpp

Source group: `group-006050-66f91380c3d0`
Grouped report: `Docs/researches/groups/group-006050-66f91380c3d0_research.md`

## `sources/llvm-project/clang/test/Sema/builtin-amdgcn-atomic-inc-dec-failure.cpp`
Purpose: HIP host/device separation test for AMDGCN atomic inc/dec builtins. `test_host` intentionally references device-only builtins from host compilation and expects host errors while device mode is clean. Integration role: protects builtin host/device annotations in HIP overload resolution.
