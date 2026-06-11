# Research: sources/llvm-project/clang/test/CodeGenHIP/ballot.cpp

Source group: `group-005798-7c9f5022d8ed`
Grouped report: `Docs/researches/groups/group-005798-7c9f5022d8ed_research.md`

## `sources/llvm-project/clang/test/CodeGenHIP/ballot.cpp`
- Purpose: ensures HIP builtin ballot returns 64-bit on Windows-aux cross compilation too.
- Key items: `__builtin_amdgcn_ballot_w64`, `foo(int)`, AMDGPU GFX9 assembly check.
- Role/risk/study: ABI-sensitive because host C++ `unsigned long` width must not leak into device builtin semantics.
