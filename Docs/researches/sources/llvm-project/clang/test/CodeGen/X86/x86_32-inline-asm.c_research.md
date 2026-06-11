# Research: sources/llvm-project/clang/test/CodeGen/X86/x86_32-inline-asm.c

Source group: `group-005736-0bcbeaec570c`
Grouped report: `Docs/researches/groups/group-005736-0bcbeaec570c_research.md`

## `sources/llvm-project/clang/test/CodeGen/X86/x86_32-inline-asm.c`
Purpose: Diagnose size mismatches for 32-bit X86 inline asm constraints, including feature-sensitive `"x"` vector constraints. Important symbols/config: `func1`, `_func2/_func3/_func4` with per-function `__target__` attributes, 64-bit scalar `val`, vector globals `val128/256/512`. Dependencies/integration: `-verify` only; checks invalid input/output size diagnostics for classic register constraints and AVX/AVX512 gating for `"x"`. Risks/study notes: good map of constraint width limits and how per-function target features override TU defaults.
