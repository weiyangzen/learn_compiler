# Research: sources/llvm-project/clang/test/SemaSPIRV/BuiltIns/reflect-errors.c

Source group: `group-006091-703b86465d1d`
Grouped report: `Docs/researches/groups/group-006091-703b86465d1d_research.md`

## `sources/llvm-project/clang/test/SemaSPIRV/BuiltIns/reflect-errors.c`
Purpose: semantic checks for `__builtin_spirv_reflect`. Important symbols: `float2`; tests two-arg requirement and vector-type expectations. Dependencies: Vulkan compute SPIR-V. Integration role: protects generated builtin signature and type matching for reflection builtin. Risks/study notes: straightforward sibling of `distance-errors.c`.
