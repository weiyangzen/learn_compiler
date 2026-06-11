# Research: sources/llvm-project/clang/test/CodeGen/X86/avx512vnni-builtins.c

Source group: `group-005732-0f2d815daa38`
Grouped report: `Docs/researches/groups/group-005732-0f2d815daa38_research.md`

## `sources/llvm-project/clang/test/CodeGen/X86/avx512vnni-builtins.c`
Purpose: full-width AVX512VNNI CodeGen test for 512-bit dot-product intrinsics.  
Key symbols/config: `_mm512_{mask,maskz,}dpbusd/dpbusds/dpwssd/dpwssds_epi32` wrappers; `RUN:` lines enable only `+avx512vnni`.  
Dependencies/integration: `<immintrin.h>`; checks 512-bit LLVM intrinsics and mask `select` generation.  
Risks/study notes: complements the VL file by ensuring the base 512-bit feature path works without AVX512VL; there is no compile-time evaluation coverage.
