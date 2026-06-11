# Research: sources/llvm-project/clang/test/CodeGen/X86/x86-nontemporal.c

Source group: `group-005736-0bcbeaec570c`
Grouped report: `Docs/researches/groups/group-005736-0bcbeaec570c_research.md`

## `sources/llvm-project/clang/test/CodeGen/X86/x86-nontemporal.c`
Purpose: Validate non-temporal load/store intrinsics generate aligned loads/stores with `!nontemporal` metadata, even when `-fmax-type-align=16` would otherwise cap alignment on Darwin. Important symbols/config: stream load/store tests for 128/256/512-bit scalar and integer vectors. Dependencies/integration: `<immintrin.h>`, features through AVX512F; checks explicit alignment `16/32/64`. Risks/study notes: comments tie this to PR33830; emphasis is alignment correctness, not instruction selection.
