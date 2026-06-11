# Research: sources/llvm-project/clang/test/CodeGen/avr/address-space-avr.c

Source group: `group-005753-c2a9a2cb9504`
Grouped report: `Docs/researches/groups/group-005753-c2a9a2cb9504_research.md`

## `sources/llvm-project/clang/test/CodeGen/avr/address-space-avr.c`
Purpose: checks AVR named address spaces (`__flash`, `__flash3`) on globals, local statics, function address spaces, and calls. Key symbols are `var0/1`, `f3var0/1`, `bar.var2`, `bar.f3var2`, `foo`, and `bar`; checks ensure addrspace(1)/addrspace(4) placement. Integration is AVR Harvard-memory lowering; risk is ABI-sensitive because function and object pointers live in different spaces.
