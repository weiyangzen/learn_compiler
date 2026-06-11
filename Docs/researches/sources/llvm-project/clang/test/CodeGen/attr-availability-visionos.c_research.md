# Research: sources/llvm-project/clang/test/CodeGen/attr-availability-visionos.c

Source group: `group-005751-d81bd8b0a1a9`
Grouped report: `Docs/researches/groups/group-005751-d81bd8b0a1a9_research.md`

## `sources/llvm-project/clang/test/CodeGen/attr-availability-visionos.c`
Purpose: verifies `__builtin_available(visionOS 1.2, *)` lowers to the correct `__isPlatformVersionAtLeast` runtime probe. Important symbol is `introduced_1_1` and caller `use`; target is `arm64-apple-xros1`. Integration role is availability checking codegen for visionOS; risk is wrong platform ID or version tuple in the runtime helper call.
