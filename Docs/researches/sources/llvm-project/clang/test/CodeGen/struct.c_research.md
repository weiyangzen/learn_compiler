# Research: sources/llvm-project/clang/test/CodeGen/struct.c

Source group: `group-005775-682b8a5fba0b`
Grouped report: `Docs/researches/groups/group-005775-682b8a5fba0b_research.md`

## `sources/llvm-project/clang/test/CodeGen/struct.c`
Purpose: broad smoke suite for C struct semantics in CodeGen: anonymous structs, nested members, pointer indirection, self-referential types, returned structs, flexible arrays, compound literals, packed structs, `va_arg` of structs, and forward-declared struct return types. There are no exact IR checks; success is “emit LLVM without crashing/miscompiling obvious constructs.” Risk is aggregate lvalue/rvalue handling across many old C corner cases.
