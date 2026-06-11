# Research: sources/llvm-project/clang/test/SemaSPIRV/BuiltIns/smoothstep-errors.c

Source group: `group-006091-703b86465d1d`
Grouped report: `Docs/researches/groups/group-006091-703b86465d1d_research.md`

## `sources/llvm-project/clang/test/SemaSPIRV/BuiltIns/smoothstep-errors.c`
Purpose: verifies `__builtin_spirv_smoothstep` enforces 3 args, float-only inputs, all-args-same-type, and return-type compatibility. Important symbols: `float2`, `float3`, mixed scalar/vector mismatch cases. Dependencies: SPIR-V Vulkan compute triple. Integration role: protects polymorphic builtin matching for a common math intrinsic. Risks: repetitive but important for consistent diagnostics across related builtins. Study notes: structure parallels `faceforward-errors.c`.
