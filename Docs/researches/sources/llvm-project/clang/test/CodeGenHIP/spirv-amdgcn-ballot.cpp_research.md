# Research: sources/llvm-project/clang/test/CodeGenHIP/spirv-amdgcn-ballot.cpp

Source group: `group-005798-7c9f5022d8ed`
Grouped report: `Docs/researches/groups/group-005798-7c9f5022d8ed_research.md`

## `sources/llvm-project/clang/test/CodeGenHIP/spirv-amdgcn-ballot.cpp`
- Purpose: SPIR-V AMDGCN variant of the 64-bit ballot test.
- Key items: `foo(int)` returning `unsigned long long`, lowering to `@llvm.amdgcn.ballot.i64`.
- Role/risk/study: confirms the same width guarantee on the SPIR-V HIP path.
