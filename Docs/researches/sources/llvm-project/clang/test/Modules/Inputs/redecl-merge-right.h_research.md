# Research: sources/llvm-project/clang/test/Modules/Inputs/redecl-merge-right.h

Source group: `group-005837-b2d8e800bf38`
Grouped report: `Docs/researches/groups/group-005837-b2d8e800bf38_research.md`

## `sources/llvm-project/clang/test/Modules/Inputs/redecl-merge-right.h`
Right-side counterpart defining `Super`, `A : Super`, repeated protocols, structs, typedefs, overloaded/static functions, vars, import of explicit submodule, `ClassWithDef`, and noreturn attrs. Role is the other half of redeclaration merge matrix. Risk/study: mismatched storage class and typedef conflicts are intentional merge cases.
