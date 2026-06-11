# Research: sources/llvm-project/clang/test/SemaSPIRV/BuiltIns/invalid_target_cl.c

Source group: `group-006091-703b86465d1d`
Grouped report: `Docs/researches/groups/group-006091-703b86465d1d_research.md`

## `sources/llvm-project/clang/test/SemaSPIRV/BuiltIns/invalid_target_cl.c`
Purpose: target-gating test for builtins only valid on `spirv32/64`, not Vulkan-flavored SPIR-V. Important symbols: `__builtin_spirv_generic_cast_to_ptr_explicit`, `__builtin_spirv_length`. Dependencies: `verify=invalid` on Vulkan target and `verify=valid` on CL SPIR-V. Integration role: ensures builtin availability depends on target flavor, not just name prefix. Risks: target-detection bugs can silently expose wrong builtin surface. Study notes: `valid_builtin` is the control showing other SPIR-V builtins remain accepted.
