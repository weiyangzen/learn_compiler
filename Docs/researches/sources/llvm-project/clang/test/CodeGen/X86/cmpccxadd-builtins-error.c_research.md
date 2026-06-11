# Research: sources/llvm-project/clang/test/CodeGen/X86/cmpccxadd-builtins-error.c

Source group: `group-005732-0f2d815daa38`
Grouped report: `Docs/researches/groups/group-005732-0f2d815daa38_research.md`

## `sources/llvm-project/clang/test/CodeGen/X86/cmpccxadd-builtins-error.c`
Purpose: negative tests for CMPCCXADD immediate range and pointer-type checking on x86_64.  
Key symbols/config: `_cmpccxadd_epi{32,64}` with invalid condition code `16`, plus `_cmpccxadd_epi64` given `int *`; `expected-error` lines pin diagnostics.  
Dependencies/integration: `<immintrin.h>`; `-verify` Sema test only.  
Risks/study notes: validates both intrinsic immediate constraints `[0,15]` and typed-memory operand signatures.
