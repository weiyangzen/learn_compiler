# Research: sources/llvm-project/clang/test/CodeGen/X86/x86_64-arguments.c

Source group: `group-005736-0bcbeaec570c`
Grouped report: `Docs/researches/groups/group-005736-0bcbeaec570c_research.md`

## `sources/llvm-project/clang/test/CodeGen/X86/x86_64-arguments.c`
Purpose: Comprehensive SysV x86_64 ABI suite covering scalar, aggregate, vector, varargs, AVX/AVX512 transitions, `__int128`, `_BitInt(128)`, and debug info for `__va_list_tag`. Important symbols/config: numerous `f0`-`f74` tests, AVX/AVX512-specific declarations, varargs helpers `test49`-`test64`, aggregate/vector wrappers, `f65/f66` edge cases. Dependencies/integration: uses `stdarg.h`, multiple target-feature runs; checks signature coercions, byval alignments, va_arg register-save logic, and feature-dependent passing of `__m256/__m512` aggregates. Risks/study notes: one of the densest ABI references in this subset; comments capture intentional policy such as always passing some large vectors in memory for varargs stability.
