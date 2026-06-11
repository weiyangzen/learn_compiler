# Research: sources/llvm-project/clang/test/SemaSPIRV/BuiltIns/invalid_target_vk.c

Source group: `group-006091-703b86465d1d`
Grouped report: `Docs/researches/groups/group-006091-703b86465d1d_research.md`

## `sources/llvm-project/clang/test/SemaSPIRV/BuiltIns/invalid_target_vk.c`
Purpose: inverse of the prior file: builtin `__builtin_spirv_reflect` requires Vulkan-style SPIR-V target, not generic CL SPIR-V. Important symbols: `call(float2 X, float2 Y)`. Dependencies: swapped `verify=valid/invalid` runs. Integration role: target-specific gating for graphics-oriented builtins. Risks/study notes: same pattern as `invalid_target_cl.c`, opposite target policy.
