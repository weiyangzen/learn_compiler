# Research: sources/llvm-project/clang/test/SemaCXX/builtins.cpp

Source group: `group-006064-e189ba78c6a0`
Grouped report: `Docs/researches/groups/group-006064-e189ba78c6a0_research.md`

## `sources/llvm-project/clang/test/SemaCXX/builtins.cpp`
Purpose: broad miscellaneous builtin regression suite. Important symbols: `CFSTR`/`NSSTR`, `equal<&__builtin_strcmp>`, `__builtin_addressof`, `__builtin_function_start`, `test_launder` helpers, `test_builtin_complex`, optional `_MSC_VER` `__noop` block. Dependencies/config: C++11 and C++1z, exceptions, pointer-auth intrinsics, platform conditionals. Integration role: covers direct-call restrictions, opaque constant-address behavior in constexpr, launder typing/diagnostics, invalid Microsoft builtin usage on non-MS targets, complex builtin argument validation, and several crash regressions. Risks/study notes: this is a “grab bag”; many unrelated behaviors are frozen in one file, so small frontend changes can surface here first.
