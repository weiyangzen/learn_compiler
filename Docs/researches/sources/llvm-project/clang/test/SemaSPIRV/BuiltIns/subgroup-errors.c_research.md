# Research: sources/llvm-project/clang/test/SemaSPIRV/BuiltIns/subgroup-errors.c

Source group: `group-006091-703b86465d1d`
Grouped report: `Docs/researches/groups/group-006091-703b86465d1d_research.md`

## `sources/llvm-project/clang/test/SemaSPIRV/BuiltIns/subgroup-errors.c`
Purpose: semantic checks for subgroup-specific SPIR-V builtins. Important symbols: `int4`, `__builtin_spirv_subgroup_ballot`, `__builtin_spirv_subgroup_shuffle`, scalar/vector misuse cases. Dependencies: SPIR-V 32/64 and SYCL/OpenCL device modes. Integration role: locks special return type for ballot and scalar-only first argument requirement for shuffle. Risks: coverage is narrow but targets builtins with unusual signatures. Study notes: useful contrast between a builtin returning a fixed vector mask and one preserving arbitrary scalar payload type.
