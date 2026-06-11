# Research: sources/llvm-project/clang/test/CodeGen/X86/x86_64-mno-sse2.c

Source group: `group-005736-0bcbeaec570c`
Grouped report: `Docs/researches/groups/group-005736-0bcbeaec570c_research.md`

## `sources/llvm-project/clang/test/CodeGen/X86/x86_64-mno-sse2.c`
Purpose: Same as above but specifically for SSE2-disabled x86_64. Important symbols/config: `f1`, `f2`, `call_double`; expected errors on return and call use of `double`. Dependencies/integration: `-verify`, registered target. Risks/study notes: highlights that x86_64 baseline ABI fundamentally assumes SSE2.
