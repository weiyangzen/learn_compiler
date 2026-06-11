# Research: sources/llvm-project/clang/test/CodeGen/X86/bfloat16-convert-half.c

Source group: `group-005732-0f2d815daa38`
Grouped report: `Docs/researches/groups/group-005732-0f2d815daa38_research.md`

## `sources/llvm-project/clang/test/CodeGen/X86/bfloat16-convert-half.c`
Purpose: checks scalar cast lowering between `__bf16` and `_Float16`.  
Key symbols/config: `test_convert_from_bf16_to_fp16` and inverse function; `RUN:` pipeline sends IR through `opt -passes=mem2reg`.  
Dependencies/integration: no headers; expected implementation is always `fpext` to `float` then `fptrunc` to destination type.  
Risks/study notes: this encodes that direct bf16<->half conversion is modeled via FP32, which matters for semantics and optimization expectations.
