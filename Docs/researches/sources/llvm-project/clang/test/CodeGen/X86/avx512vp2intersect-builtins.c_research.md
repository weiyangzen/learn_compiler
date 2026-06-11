# Research: sources/llvm-project/clang/test/CodeGen/X86/avx512vp2intersect-builtins.c

Source group: `group-005732-0f2d815daa38`
Grouped report: `Docs/researches/groups/group-005732-0f2d815daa38_research.md`

## `sources/llvm-project/clang/test/CodeGen/X86/avx512vp2intersect-builtins.c`
Purpose: verifies 512-bit VP2INTERSECT intrinsics.  
Key symbols/config: `_mm512_2intersect_epi32` and `_mm512_2intersect_epi64` wrappers with mask pointer outputs; `RUN:` lines cover C/C++ and i386/x86_64 unknown targets with `+avx512vp2intersect`.  
Dependencies/integration: `<immintrin.h>`; checks tuple-return intrinsics `llvm.x86.avx512.vp2intersect.{d,q}.512`.  
Risks/study notes: this is mainly a lowering/ABI smoke test; the out-mask element widths differ (`__mmask16` for dwords, `__mmask8` for qwords), which is easy to regress in headers.
