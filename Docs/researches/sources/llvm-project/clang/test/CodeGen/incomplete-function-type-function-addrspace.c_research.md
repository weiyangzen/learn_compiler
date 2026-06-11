# Research: sources/llvm-project/clang/test/CodeGen/incomplete-function-type-function-addrspace.c

Source group: `group-005767-51fcee18b3f6`
Grouped report: `Docs/researches/groups/group-005767-51fcee18b3f6_research.md`

## `sources/llvm-project/clang/test/CodeGen/incomplete-function-type-function-addrspace.c`
Purpose: AVR-specific version of the incomplete-function-type regression, additionally checking function address space propagation. Symbols mirror the previous file, but checks require `addrspace(1)` on functions, pointers, allocas, and calls. Dependencies are AVR Harvard-style function address spaces plus incomplete-type handling. Integration role is ABI correctness for function pointers under delayed type completion.
