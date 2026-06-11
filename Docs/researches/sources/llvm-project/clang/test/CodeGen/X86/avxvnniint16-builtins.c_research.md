# Research: sources/llvm-project/clang/test/CodeGen/X86/avxvnniint16-builtins.c

Source group: `group-005732-0f2d815daa38`
Grouped report: `Docs/researches/groups/group-005732-0f2d815daa38_research.md`

## `sources/llvm-project/clang/test/CodeGen/X86/avxvnniint16-builtins.c`
Purpose: tests AVXVNNIINT16/AVX10.2 dot-product intrinsics over 16-bit lanes.  
Key symbols/config: wrappers for signed/unsigned and saturating/non-saturating combinations `_dpwsud`, `_dpwsuds`, `_dpwusd`, `_dpwusds`, `_dpwuud`, `_dpwuuds` in 128/256-bit forms; `RUN:` lines also accept `+avx10.2` as an alternate enable path.  
Dependencies/integration: `<immintrin.h>` only; expected lowering uses `llvm.x86.avx2.vpdp*` 128/256 intrinsics.  
Risks/study notes: this test is mostly about feature plumbing and builtin naming matrix; sharing AVX2-namespaced LLVM intrinsics is easy to miss.
