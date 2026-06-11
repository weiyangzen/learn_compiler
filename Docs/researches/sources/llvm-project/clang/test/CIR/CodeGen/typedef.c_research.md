# Research: sources/llvm-project/clang/test/CIR/CodeGen/typedef.c

Source group: `group-005063-61bc7b1df8ea`
Grouped report: `Docs/researches/groups/group-005063-61bc7b1df8ea_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/typedef.c`
Purpose: verifies local typedefs to anonymous structs produce stable CIR/LLVM record allocation code.

Important symbols/configuration: `local_typedef` defines `typedef struct { int a; } Struct;` and allocates `Struct s;`. CIR expects `!rec_Struct`; LLVM/OGCG expect `%struct.Struct`.

Dependencies/integration: this is a naming/type-lowering test, not a behavior test. It checks that local typedef-created record types survive into backend-visible type nodes with correct alignment and stack allocation.

Risks/study notes: the important detail is identity and naming, not field access. Good minimal reference when debugging anonymous-record typedef lowering.
