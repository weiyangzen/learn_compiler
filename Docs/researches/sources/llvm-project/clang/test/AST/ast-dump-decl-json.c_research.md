# Research: sources/llvm-project/clang/test/AST/ast-dump-decl-json.c

Source group: `group-005014-167549e6fa97`
Grouped report: `Docs/researches/groups/group-005014-167549e6fa97_research.md`

## `sources/llvm-project/clang/test/AST/ast-dump-decl-json.c`
Purpose: broad JSON-dump coverage for C declarations, labels, typedefs, records, enums, anonymous aggregates, indirect fields, functions, storage classes, TLS, and initializers. It also imports `Inputs/json-dump-include.h` to verify included-source locations and alias typing. Integration is the JSON dumper’s declaration schema; risk is very high because checks pin offsets, nested ranges, and many shape details.
