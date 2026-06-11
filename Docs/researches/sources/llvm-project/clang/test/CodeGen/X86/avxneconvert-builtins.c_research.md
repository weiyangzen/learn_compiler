# Research: sources/llvm-project/clang/test/CodeGen/X86/avxneconvert-builtins.c

Source group: `group-005732-0f2d815daa38`
Grouped report: `Docs/researches/groups/group-005732-0f2d815daa38_research.md`

## `sources/llvm-project/clang/test/CodeGen/X86/avxneconvert-builtins.c`
Purpose: verifies AVXNECONVERT broadcast and narrow/expand conversion intrinsics between BF16/half and FP32.  
Key symbols/config: wrappers for `_mm{,256}_bcstnebf16_ps`, `_bcstnesh_ps`, `_cvtnee*`, `_cvtneo*`, and `_cvtneps_avx_pbh`; `RUN:` lines require `+avx2 +avxneconvert` and disable a GNU statement-expression warning.  
Dependencies/integration: `<immintrin.h>` and `<stddef.h>`; checks dedicated LLVM intrinsics such as `llvm.x86.vbcstnebf162ps128` and `llvm.x86.vcvtneps2bf16*`.  
Risks/study notes: this file is useful for understanding the “even/odd” lane split APIs (`nee`/`neo`) and that some conversions take pointers to opaque BF16/half vector wrapper types rather than value operands.
