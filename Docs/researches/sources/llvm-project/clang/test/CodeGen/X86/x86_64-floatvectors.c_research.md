# Research: sources/llvm-project/clang/test/CodeGen/X86/x86_64-floatvectors.c

Source group: `group-005736-0bcbeaec570c`
Grouped report: `Docs/researches/groups/group-005736-0bcbeaec570c_research.md`

## `sources/llvm-project/clang/test/CodeGen/X86/x86_64-floatvectors.c`
Purpose: Regression tests for `__builtin_va_arg` on small float/double vector-like structs so in-register extraction does not exceed alloca size and get SROA’d away incorrectly. Important symbols/config: `vec3f`, `vec4f`, `vec2d`, mixed float/double structs, functions `Vec3FTest` through `Vec1D1FTest`. Dependencies/integration: checks register-branch copies into exact temporary aggregate layouts using GEPs into synthetic `{ <2 x float>, ... }` structs. Risks/study notes: very targeted to va_arg lowering correctness and optimizer interaction.
