# Research: sources/llvm-project/clang/test/Sema/attr-nonblocking-sema.cpp

Source group: `group-006049-6f7c267cfa1e`
Grouped report: `Docs/researches/groups/group-006049-6f7c267cfa1e_research.md`

## `sources/llvm-project/clang/test/Sema/attr-nonblocking-sema.cpp`
Purpose: sema-level syntax and redeclaration testbed for `nonblocking`/`nonallocating`/`blocking`/`allocating`, including subject placement, argument counts, type conversions, virtual overrides, redeclarations, overloads, and computed boolean arguments. Important symbols are `type_conversions`, `PTMF`, `Base`/`Derived`, and templated `ambiguous`; risk is high because these attributes affect both declaration merging and attributed function-pointer types.
