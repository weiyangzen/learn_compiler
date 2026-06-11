# Research: sources/llvm-project/clang/test/CodeGen/attr-loader-uninitialized.c

Source group: `group-005753-c2a9a2cb9504`
Grouped report: `Docs/researches/groups/group-005753-c2a9a2cb9504_research.md`

## `sources/llvm-project/clang/test/CodeGen/attr-loader-uninitialized.c`
Purpose: verifies `loader_uninitialized` produces `undef` globals instead of zero-initialized storage, including tentative definitions, arrays, structs, non-default address spaces, and `__private_extern__`. Key symbols are `tentative_attr_first/second`, `array`, `i`, `j1..j99`, and `private_extern_ok`. Integration is ABI-relevant global lowering; study note is that address-space preservation matters as much as the `undef` initializer.
