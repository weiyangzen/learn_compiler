# Research: sources/llvm-project/clang/test/CodeGen/avr/functionptr-addrspace.c

Source group: `group-005753-c2a9a2cb9504`
Grouped report: `Docs/researches/groups/group-005753-c2a9a2cb9504_research.md`

## `sources/llvm-project/clang/test/CodeGen/avr/functionptr-addrspace.c`
Purpose: verifies that function pointer locals on AVR are allocated as `ptr addrspace(1)`. The only symbol is local `p` in `main`. Integration is fundamental AVR type lowering for code pointers.
