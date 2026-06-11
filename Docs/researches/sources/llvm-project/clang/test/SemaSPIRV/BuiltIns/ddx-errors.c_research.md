# Research: sources/llvm-project/clang/test/SemaSPIRV/BuiltIns/ddx-errors.c

Source group: `group-006091-703b86465d1d`
Grouped report: `Docs/researches/groups/group-006091-703b86465d1d_research.md`

## `sources/llvm-project/clang/test/SemaSPIRV/BuiltIns/ddx-errors.c`
Purpose: argument-count/type diagnostics for `__builtin_spirv_ddx`. Important symbols: `float2` vector typedef; tests too few/many args, non-float input, and mismatched scalar return. Dependencies: `-triple spirv-pc-vulkan-pixel -verify`. Integration role: protects builtin signature checking for derivative operations in fragment/pixel SPIR-V mode. Risks: wording comes from builtin table + common call diagnostics. Study notes: derivative builtins require scalar or vector floating input and return matching type.
