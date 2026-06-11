# Research: sources/llvm-project/clang/test/CodeGen/X86/sse4a-builtins.c

Source group: `group-005735-6c98b9652032`
Grouped report: `Docs/researches/groups/group-005735-6c98b9652032_research.md`

## `sources/llvm-project/clang/test/CodeGen/X86/sse4a-builtins.c`
- Purpose: covers AMD SSE4a intrinsics for bit-field extract/insert and scalar streaming stores.
- Key symbols/config: `_mm_extracti_si64`, `_mm_extract_si64`, `_mm_inserti_si64`, `_mm_insert_si64`, `_mm_stream_sd`, `_mm_stream_ss`; run lines require `+sse4a`.
- Dependencies/integration: uses `<x86intrin.h>`; checks lowering to `llvm.x86.sse4a.extrqi/extrq/insertqi/insertq` plus nontemporal scalar stores.
- Risks/study notes: niche ISA coverage; helpful for distinguishing Intel SSE4.1/4.2 from AMD-specific SSE4a. Streaming store checks also confirm pointer-typed overloads.
