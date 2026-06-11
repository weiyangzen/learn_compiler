# Research: sources/llvm-project/clang/test/SemaSPIRV/BuiltIns/distance-errors.c

Source group: `group-006091-703b86465d1d`
Grouped report: `Docs/researches/groups/group-006091-703b86465d1d_research.md`

## `sources/llvm-project/clang/test/SemaSPIRV/BuiltIns/distance-errors.c`
Purpose: checks `__builtin_spirv_distance` call arity and vector-typed parameter expectations. Important symbols: `float2`; invalid scalar `double`/`int` arguments demonstrate the builtin is vector-oriented here. Dependencies: `spirv-pc-vulkan-compute`. Integration role: locks generated builtin prototypes and implicit-conversion diagnostics. Risks: test reflects builtin declaration strategy rather than higher-level semantic phrasing. Study notes: unlike `ddx`, the error text comes from ordinary parameter-type mismatch.
