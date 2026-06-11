# Research: sources/llvm-project/clang/test/CodeGen/variadic-nvptx.c

Source group: `group-005776-1bf0a72588ea`
Grouped report: `Docs/researches/groups/group-005776-1bf0a72588ea_research.md`

## `sources/llvm-project/clang/test/CodeGen/variadic-nvptx.c`
Purpose: validates NVPTX varargs lowering and default promotions for scalars, structs, vectors, and small aggregates. Symbols `foo`, `bar`, `varargs_simple`, `varargs_complex`, and `S`; risk is device-side ABI mismatches in promoted argument packing.
