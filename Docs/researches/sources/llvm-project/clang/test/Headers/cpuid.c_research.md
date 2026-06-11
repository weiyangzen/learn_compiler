# Research: sources/llvm-project/clang/test/Headers/cpuid.c

Source group: `group-005825-171d2fe05841`
Grouped report: `Docs/researches/groups/group-005825-171d2fe05841_research.md`

## `sources/llvm-project/clang/test/Headers/cpuid.c`
- Purpose: IR-lowering test for `<cpuid.h>` macros/functions on x86-32 and x86-64.
- Notes: `__cpuid`, `__cpuid_count`, and `__cpuidex` are expected to become inline asm with the correct RBX-preservation sequence on x86-64 and direct `cpuid` asm on i386; this is ABI-sensitive because register constraints must be exact.
