# Research: sources/llvm-project/clang/test/CodeGen/X86/bfloat16.cpp

Source group: `group-005732-0f2d815daa38`
Grouped report: `Docs/researches/groups/group-005732-0f2d815daa38_research.md`

## `sources/llvm-project/clang/test/CodeGen/X86/bfloat16.cpp`
Purpose: compares native bf16 arithmetic lowering with fallback promotion when `+fullbf16` is absent.  
Key symbols/config: `test_scalar` and `test_vector` over `__bf16` and `v8bfloat16`; dual `CHECK`/`CHECK-NBF16` prefixes distinguish direct `fadd/fsub/fmul/fdiv` on bf16 from `fpext` to float + `fptrunc` back.  
Dependencies/integration: no headers; `RUN:` lines toggle only the target feature.  
Risks/study notes: high-value test for target-feature-dependent semantic lowering; vector and scalar paths are both covered, so regressions can come from either Sema type support or IR generation.
