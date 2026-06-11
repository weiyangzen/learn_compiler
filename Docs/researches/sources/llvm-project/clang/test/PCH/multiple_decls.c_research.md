# Research: sources/llvm-project/clang/test/PCH/multiple_decls.c

Source group: `group-006019-712e0a0755ad`
Grouped report: `Docs/researches/groups/group-006019-712e0a0755ad_research.md`

## `sources/llvm-project/clang/test/PCH/multiple_decls.c`
Purpose: validates that the AST printer and PCH deserializer handle namespaces where a tag name and function name are shared (`wide`, `narrow`). It depends on `multiple_decls.h`, then uses both the function and struct forms in one TU. Risk is declaration-name lookup confusing tags and ordinary identifiers after deserialization.
