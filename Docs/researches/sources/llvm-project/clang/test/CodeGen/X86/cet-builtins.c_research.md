# Research: sources/llvm-project/clang/test/CodeGen/X86/cet-builtins.c

Source group: `group-005732-0f2d815daa38`
Grouped report: `Docs/researches/groups/group-005732-0f2d815daa38_research.md`

## `sources/llvm-project/clang/test/CodeGen/X86/cet-builtins.c`
Purpose: CodeGen coverage for CET shadow-stack intrinsics across 32-bit and 64-bit targets.  
Key symbols/config: wrappers for `_incssp{d,q}`, `_inc_ssp`, `_rdssp{d,q}`, `_get_ssp`, `_saveprevssp`, `_rstorssp`, `_wrss{d,q}`, `_wruss{d,q}`, `_setssbsy`, `_clrssbsy`; `CHECK` prefixes split i386 and x86_64 behavior.  
Dependencies/integration: `<immintrin.h>`; lowers to numerous `llvm.x86.*` CET intrinsics.  
Risks/study notes: useful for understanding polymorphic frontend APIs like `_inc_ssp` and `_get_ssp`, whose lowering changes with target word size.
