# Research: sources/llvm-project/clang/test/CodeGen/X86/x86-GCC-inline-asm-Y-constraints.c

Source group: `group-005736-0bcbeaec570c`
Grouped report: `Docs/researches/groups/group-005736-0bcbeaec570c_research.md`

## `sources/llvm-project/clang/test/CodeGen/X86/x86-GCC-inline-asm-Y-constraints.c`
Purpose: Check that GCC-style X86 `Y*` asm constraints survive Clang lowering into LLVM IR constraint strings. Important symbols/config: `f_Ym`, `f_Yi`, `f_Yt`, `f_Y2`, `f_Yz`; target CPU `skx`. Dependencies/integration: `<xmmintrin.h>` for vector/MMX types; comments note MC-layer tests cover actual semantics, while this file only validates IR constraint encoding like `=^Yi` and tied operands. Risks/study notes: no execution semantics tested here; value is mainly in front-end constraint translation stability.
