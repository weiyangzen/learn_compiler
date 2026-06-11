# Research: sources/llvm-project/clang/test/AST/ast-dump-funcs-multiversion.c

Source group: `group-005017-87b6d30f72cd`
Grouped report: `Docs/researches/groups/group-005017-87b6d30f72cd_research.md`

## `sources/llvm-project/clang/test/AST/ast-dump-funcs-multiversion.c`
- Purpose: textual AST coverage for C function multiversioning classification.
- Important symbols/configuration: compares unattributed declarations that later gain `target("default")`, a plain targeted function (`TestNonMVF`), and a retroactively multiversioned function with multiple target attributes (`mmx`, `sse`). Runs both direct and via PCH.
- Integration/risk/study notes: checks the `multiversion` marker on `FunctionDecl` output rather than codegen. Risk area is semantic classification when declarations are seen in different orders or merged across serialization.
