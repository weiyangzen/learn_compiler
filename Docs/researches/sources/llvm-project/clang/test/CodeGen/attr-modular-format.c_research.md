# Research: sources/llvm-project/clang/test/CodeGen/attr-modular-format.c

Source group: `group-005753-c2a9a2cb9504`
Grouped report: `Docs/researches/groups/group-005753-c2a9a2cb9504_research.md`

## `sources/llvm-project/clang/test/CodeGen/attr-modular-format.c`
Purpose: checks lowering of `modular_format` into a compact `"modular-format"` IR attribute string, including duplication and argument-order normalization. Key symbols are `printf`, `myprintf`, `redecl`, `order1/2`, and `duplicate_identical`. Integration is attribute encoding for format-aware tooling; risk is any change in serialization order since the test matches the exact comma-joined payload.
