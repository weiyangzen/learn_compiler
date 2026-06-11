# Research: sources/llvm-project/clang/test/Sema/builtin-pragma-intrinsic.c

Source group: `group-006050-66f91380c3d0`
Grouped report: `Docs/researches/groups/group-006050-66f91380c3d0_research.md`

## `sources/llvm-project/clang/test/Sema/builtin-pragma-intrinsic.c`
Purpose: tests whether `#pragma intrinsic(_InterlockedOr64)` from a system header or local file makes the builtin declaration available before/after use on Windows ARM64. `foo` calls through a macro from `builtin-system-header.h`, and diagnostics differ by compile-time macro configuration. Integration role: covers interaction between pragma-driven intrinsic exposure and undeclared-library-function diagnostics.
