# Research: sources/llvm-project/clang/test/CodeGen/AMDGPU/full-bf16.c

Source group: `group-005164-ecc560b816fc`
Grouped report: `Docs/researches/groups/group-005164-ecc560b816fc_research.md`

## `sources/llvm-project/clang/test/CodeGen/AMDGPU/full-bf16.c`
- Purpose: simple bf16 coverage test ensuring `__bf16` arithmetic on many AMDGPU CPUs lowers to LLVM `bfloat` loads/stores and `fdiv`.
- Important symbols/integration: single function `div(__bf16, __bf16)` and many `RUN` lines across `tahiti` through `gfx1250`. Risk is low but targeted: if frontend type lowering or ABI handling for `__bf16` changes, this catches it immediately.
