# Research: sources/llvm-project/clang/test/SemaSPIRV/BuiltIns/refract-errors.c

Source group: `group-006091-703b86465d1d`
Grouped report: `Docs/researches/groups/group-006091-703b86465d1d_research.md`

## `sources/llvm-project/clang/test/SemaSPIRV/BuiltIns/refract-errors.c`
Purpose: richer type validation for `__builtin_spirv_refract`. Important symbols: `float2`, `float3`, `_Float16`/`half2`; checks 3-arg arity, 16/32-bit float-only rule, matching first-two argument types, and scalar element compatibility for the third arg. Dependencies: SPIR-V Vulkan compute triple. Integration role: covers element-width-sensitive builtin semantics, which are more ABI-meaningful than plain arity tests. Risks: half/float diagnostics can shift if overload selection is generalized. Study notes: this is one of the most semantically detailed SPIR-V builtin tests in the set.
