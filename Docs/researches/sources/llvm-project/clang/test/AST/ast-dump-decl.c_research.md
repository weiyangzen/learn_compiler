# Research: sources/llvm-project/clang/test/AST/ast-dump-decl.c

Source group: `group-005014-167549e6fa97`
Grouped report: `Docs/researches/groups/group-005014-167549e6fa97_research.md`

## `sources/llvm-project/clang/test/AST/ast-dump-decl.c`
Purpose: textual AST baseline for C declarations, parallel to the JSON version, with extra module-mode coverage via `MODULES` and `__module_private__`. It exercises labels, typedefs, enums, records, anonymous fields, indirect fields, function prototypes/definitions, TLS vars, and module-private decls, plus a top-level `TranslationUnitDecl` sanity check. Integration is core C declaration dumping and module visibility annotations; risk is moderate because it mixes normal and module-local AST expectations.
