# Research: sources/llvm-project/clang/test/CodeGenCXX/builtin-amdgcn-atomic-inc-dec.cpp

Source group: `group-005781-cd8444ecdb84`
Grouped report: `Docs/researches/groups/group-005781-cd8444ecdb84_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/builtin-amdgcn-atomic-inc-dec.cpp`
Extensive HIP/device CodeGen test for `__builtin_amdgcn_atomic_inc{32,64}` and `dec{32,64}` across plain/volatile pointers, shared/global/constant address spaces, and multiple memory orders and scopes. Checks compare `amdgcn-amd-amdhsa` vs `spirv64-amd-amdhsa`, validating `atomicrmw uinc_wrap/udec_wrap`, syncscope mapping (`workgroup/agent/wavefront` vs `workgroup/device/subgroup`), address-space casts, volatile propagation, and `!amdgpu.no.fine.grained.memory` metadata. This is ABI/binary-tooling relevant because it pins target-specific IR contracts for AMDGPU and SPIR-V backends; study note is that even constant address space is treated via explicit addrspacecasts rather than special intrinsics.
