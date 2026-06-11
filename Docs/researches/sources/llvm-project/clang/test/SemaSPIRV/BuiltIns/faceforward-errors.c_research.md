# Research: sources/llvm-project/clang/test/SemaSPIRV/BuiltIns/faceforward-errors.c

Source group: `group-006091-703b86465d1d`
Grouped report: `Docs/researches/groups/group-006091-703b86465d1d_research.md`

## `sources/llvm-project/clang/test/SemaSPIRV/BuiltIns/faceforward-errors.c`
Purpose: semantic checks for `__builtin_spirv_faceforward`. Important symbols: `float2`, `float3`; tests arity, first-argument float requirement, same-type enforcement across all arguments, and return-type compatibility. Dependencies: SPIR-V Vulkan compute triple. Integration role: protects stricter multi-argument type coherence rules for this geometric builtin. Risks: multiple nearly identical mismatch cases mostly exist to pin which argument comparison path fires. Study notes: the builtin is polymorphic but only over exactly matching float scalar/vector types.
