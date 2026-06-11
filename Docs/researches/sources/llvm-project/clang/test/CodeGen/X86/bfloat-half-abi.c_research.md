# Research: sources/llvm-project/clang/test/CodeGen/X86/bfloat-half-abi.c

Source group: `group-005732-0f2d815daa38`
Grouped report: `Docs/researches/groups/group-005732-0f2d815daa38_research.md`

## `sources/llvm-project/clang/test/CodeGen/X86/bfloat-half-abi.c`
Purpose: duplicate ABI coverage for the same small `__bf16` struct-return cases.  
Key symbols/config: content matches `bfloat-abi.c` line-for-line.  
Dependencies/integration: same as above; likely kept to pin behavior across related test naming/history.  
Risks/study notes: because it is effectively duplicated, any ABI update must keep both files synchronized or remove redundancy deliberately.
