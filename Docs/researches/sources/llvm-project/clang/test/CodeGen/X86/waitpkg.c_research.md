# Research: sources/llvm-project/clang/test/CodeGen/X86/waitpkg.c

Source group: `group-005736-0bcbeaec570c`
Grouped report: `Docs/researches/groups/group-005736-0bcbeaec570c_research.md`

## `sources/llvm-project/clang/test/CodeGen/X86/waitpkg.c`
Purpose: Verify WAITPKG intrinsics map to LLVM X86 intrinsics on both 32/64-bit triples. Important symbols/config: `test_umonitor`, `test_umwait`, `test_tpause`; requires `-target-feature +waitpkg`. Dependencies/integration: `<immintrin.h>`, `stdint.h`, `stddef.h`; checks `_umonitor/_umwait/_tpause` lower to `llvm.x86.umonitor`, `llvm.x86.umwait`, `llvm.x86.tpause`, with 64-bit counters split into 32-bit pieces in IR signatures. Risks/study notes: narrow smoke coverage only; no diagnostic or feature-gating negative cases.
