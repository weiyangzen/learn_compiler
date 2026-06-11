# Research: sources/llvm-project/clang/test/CodeGen/X86/builtin-movdir.c

Source group: `group-005732-0f2d815daa38`
Grouped report: `Docs/researches/groups/group-005732-0f2d815daa38_research.md`

## `sources/llvm-project/clang/test/CodeGen/X86/builtin-movdir.c`
Purpose: tests MOVDIRI/MOVDIR64B intrinsics.  
Key symbols/config: wrappers for `_directstoreu_u32`, `_directstoreu_u64` (x86_64 only), and `_movdir64b`; file also checks intrinsic declarations.  
Dependencies/integration: `<immintrin.h>` and `<stdint.h>`; IR uses `llvm.x86.directstore32/64` and `llvm.x86.movdir64b`.  
Risks/study notes: this covers both frontend lowering and the exact intrinsic prototypes, which matters for pointer/address-space handling.
