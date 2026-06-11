# Research: sources/llvm-project/clang/test/CodeGen/X86/bfloat-abi.c

Source group: `group-005732-0f2d815daa38`
Grouped report: `Docs/researches/groups/group-005732-0f2d815daa38_research.md`

## `sources/llvm-project/clang/test/CodeGen/X86/bfloat-abi.c`
Purpose: ABI test for how small structs containing `__bf16` are returned on x86_64 Linux.  
Key symbols/config: a progression of struct shapes (`bfloat1` through `bfloat5`, mixed float/bfloat layouts) with simple constructors; `CHECK` lines assert exact LLVM return types such as `bfloat`, `<2 x bfloat>`, `<4 x half>`, or mixed aggregates.  
Dependencies/integration: no includes; this is pure frontend ABI lowering.  
Risks/study notes: the surprising cases are mixed `float`/`__bf16` layouts lowering via `<4 x half>` or `{ <4 x half>, bfloat }`; these tests are ABI-contract critical and not about execution semantics.
