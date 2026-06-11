# Research: sources/llvm-project/clang/test/CodeGen/Sparc/sparc-vaarg.c

Source group: `group-005716-98b70ae6d7f6`
Grouped report: `Docs/researches/groups/group-005716-98b70ae6d7f6_research.md`

## `sources/llvm-project/clang/test/CodeGen/Sparc/sparc-vaarg.c`
Purpose: Verifies SPARC `va_arg` lowering for scalars, structs, and enums. Important symbols are `get_int`, `get_struct`, `get_enum`, plus globals `dest` and `enum_dest`; the checks distinguish direct integer extraction from pointer-based struct retrieval followed by memcpy. Integration role is ABI-sensitive varargs lowering. Risk/study note: only a few representative types are covered, so corner cases like larger aggregates or floating-point varargs are outside this file.
