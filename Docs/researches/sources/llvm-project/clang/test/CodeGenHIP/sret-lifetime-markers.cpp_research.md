# Research: sources/llvm-project/clang/test/CodeGenHIP/sret-lifetime-markers.cpp

Source group: `group-005798-7c9f5022d8ed`
Grouped report: `Docs/researches/groups/group-005798-7c9f5022d8ed_research.md`

## `sources/llvm-project/clang/test/CodeGenHIP/sret-lifetime-markers.cpp`
- Purpose: regression for lifetime markers on sret temporaries in GPU address spaces.
- Key items: templated `SuperScalar<N>`, `atomic_fetch_add`, `add_functor<4>`; checks temporary alloca and `llvm.lifetime.start/end` use alloca AS (`p5` on AMDGPU, `p0` local allocas on SPIR-V), not the sret pointer’s AS.
- Role/risk/study: backend-assertion prevention test around mismatched address spaces during lifetime end emission.
