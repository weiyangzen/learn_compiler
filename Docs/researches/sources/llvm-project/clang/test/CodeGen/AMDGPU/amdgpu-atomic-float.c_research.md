# Research: sources/llvm-project/clang/test/CodeGen/AMDGPU/amdgpu-atomic-float.c

Source group: `group-005164-ecc560b816fc`
Grouped report: `Docs/researches/groups/group-005164-ecc560b816fc_research.md`

## `sources/llvm-project/clang/test/CodeGen/AMDGPU/amdgpu-atomic-float.c`
- Purpose: verifies Clang emits floating-point `atomicrmw fadd/fsub` for `_Atomic float/double/_Float16` inc/dec forms on AMDGPU and SPIR-V AMD targets, including `-munsafe-fp-atomics` metadata differences.
- Important symbols/integration: functions `test_*_{post,pre}_{inc,dc}`, static `_Atomic` locals, `SAFE/UNSAFE` and `*-SPIRV` prefixes, and metadata `!amdgpu.no.fine.grained.memory`, `!amdgpu.no.remote.memory`, `!amdgpu.ignore.denormal.mode`. Risk: metadata-only changes or legalization changes can break the checks even if semantics stay correct; study the distinction that unsafe mode adds denormal-ignore metadata but does not change the opcode family here.
