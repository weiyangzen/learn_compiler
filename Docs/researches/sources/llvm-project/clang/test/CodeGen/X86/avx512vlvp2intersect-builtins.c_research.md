# Research: sources/llvm-project/clang/test/CodeGen/X86/avx512vlvp2intersect-builtins.c

Source group: `group-005732-0f2d815daa38`
Grouped report: `Docs/researches/groups/group-005732-0f2d815daa38_research.md`

## `sources/llvm-project/clang/test/CodeGen/X86/avx512vlvp2intersect-builtins.c`
Purpose: checks AVX512VP2INTERSECT lowering for VL-width 128/256-bit forms.  
Key symbols/config: four `test_mm{,256}_2intersect_epi{32,64}` functions writing result masks through pointer out-params; `RUN:` lines use unknown triples and `+avx512vp2intersect +avx512vl`.  
Dependencies/integration: `<immintrin.h>` only; expected IR is a tuple result from `llvm.x86.avx512.vp2intersect.{d,q}.{128,256}` followed by `extractvalue`.  
Risks/study notes: this validates ABI shape for dual-mask returns as much as instruction selection; failures may come from header signatures or from struct/aggregate lowering, not just builtin mapping.
