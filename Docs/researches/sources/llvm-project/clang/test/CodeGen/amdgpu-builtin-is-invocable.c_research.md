# Research: sources/llvm-project/clang/test/CodeGen/amdgpu-builtin-is-invocable.c

Source group: `group-005738-50db1d154e67`
Grouped report: `Docs/researches/groups/group-005738-50db1d154e67_research.md`

## `sources/llvm-project/clang/test/CodeGen/amdgpu-builtin-is-invocable.c`
Purpose: tests target- and environment-dependent behavior of `__builtin_amdgcn_is_invocable`, producing either constant false/true control flow or SPIR-V specialization constants. Important symbols/config: `foo`, queried builtins `permlanex16`, `permlanex16_var`, `ashr_pk_i8_i32`, prefixes for `gfx900/gfx1010/spirv64`, and `llvm.spv.named.boolean.spec.constant`; integration is feature-predicate lowering for concrete AMDGPU vs SPIR-V environments. Risks/study notes: SPIR-V path intentionally keeps the predicate symbolic, so replacing it with constant folding would break specialization behavior.
