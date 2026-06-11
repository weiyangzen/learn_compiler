# Research: sources/llvm-project/clang/test/CodeGen/X86/avxvnni-builtins.c

Source group: `group-005732-0f2d815daa38`
Grouped report: `Docs/researches/groups/group-005732-0f2d815daa38_research.md`

## `sources/llvm-project/clang/test/CodeGen/X86/avxvnni-builtins.c`
Purpose: verifies AVXVNNI non-AVX512 entry points, including legacy and `_avx_`-suffixed aliases.  
Key symbols/config: wrappers for 128/256-bit `_mm{,256}_dpbusd/dpbusds/dpwssd/dpwssds_epi32` and `_avx_` forms; `RUN:` lines enable `+avxvnni`.  
Dependencies/integration: `<immintrin.h>` only; all variants still lower to the same `llvm.x86.avx512.vpdp*` 128/256 intrinsics.  
Risks/study notes: the interesting integration fact is that frontend feature gating and naming differ, but backend IR nodes are shared with AVX512VL/VNNI lowering.
