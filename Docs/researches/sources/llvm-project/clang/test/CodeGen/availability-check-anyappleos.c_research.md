# Research: sources/llvm-project/clang/test/CodeGen/availability-check-anyappleos.c

Source group: `group-005753-c2a9a2cb9504`
Grouped report: `Docs/researches/groups/group-005753-c2a9a2cb9504_research.md`

## `sources/llvm-project/clang/test/CodeGen/availability-check-anyappleos.c`
Purpose: verifies folding and runtime-check generation for `__builtin_available(anyAppleOS ...)` versus platform-specific checks on macOS, iOS, and Android. Key functions are `test_anyappleos_*`, `test_ios_check_on_macos`, `test_macos_check_on_ios`, and `test_priority`; the main dependency is `__isPlatformVersionAtLeast` on Apple OS targets only. Integration is semantic lowering of availability checks; risk is in exact platform ID selection and compile-time folding policy.
