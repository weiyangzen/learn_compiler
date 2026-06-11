# Research: sources/llvm-project/clang/test/SemaSPIRV/BuiltIns/length-errors.c

Source group: `group-006091-703b86465d1d`
Grouped report: `Docs/researches/groups/group-006091-703b86465d1d_research.md`

## `sources/llvm-project/clang/test/SemaSPIRV/BuiltIns/length-errors.c`
Purpose: arity and input-type diagnostics for `__builtin_spirv_length`. Important symbols: `float2`, scalar `double`/`int` mismatch cases. Dependencies: SPIR-V Vulkan compute triple. Integration role: locks vector builtin signature checking. Risks: again mostly table-driven. Study notes: unlike some math builtins, scalar arguments are rejected because the declared overload expects vectors.
