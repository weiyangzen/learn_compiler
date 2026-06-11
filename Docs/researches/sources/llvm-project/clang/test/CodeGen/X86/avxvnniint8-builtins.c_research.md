# Research: sources/llvm-project/clang/test/CodeGen/X86/avxvnniint8-builtins.c

Source group: `group-005732-0f2d815daa38`
Grouped report: `Docs/researches/groups/group-005732-0f2d815daa38_research.md`

## `sources/llvm-project/clang/test/CodeGen/X86/avxvnniint8-builtins.c`
Purpose: analogous AVXVNNIINT8/AVX10.2 coverage for 8-bit dot-product families.  
Key symbols/config: wrappers for `_dpbssd`, `_dpbssds`, `_dpbsud`, `_dpbsuds`, `_dpbuud`, `_dpbuuds` in 128/256-bit widths; `RUN:` lines exercise both direct feature and `+avx10.2`.  
Dependencies/integration: `<immintrin.h>`; checks `llvm.x86.avx2.vpdp*` byte-dot intrinsics.  
Risks/study notes: no masks or constexpr here; main value is ensuring all signedness/saturation combinations are declared and lower correctly.
