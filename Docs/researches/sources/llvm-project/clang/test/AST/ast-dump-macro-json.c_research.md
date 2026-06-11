# Research: sources/llvm-project/clang/test/AST/ast-dump-macro-json.c

Source group: `group-005018-3e5835c8c185`
Grouped report: `Docs/researches/groups/group-005018-3e5835c8c185_research.md`

## `sources/llvm-project/clang/test/AST/ast-dump-macro-json.c`
- **Purpose:** Checks JSON AST location fidelity for declarations produced through macro substitution, macro-argument expansion, token pasting, and `__COUNTER__`.
- **Important symbols/config:** `%clang_cc1 -ast-dump=json`; macros `FOO`, `BAR`, `BING`, `BLIP`, `BLAP`; expected JSON fields include `spellingLoc`, `expansionLoc`, `isMacroArgExpansion`, `<scratch space>`, `previousDecl`, and mangled function names `frobble`, `quux`, `foo0`, `foo1`.
- **Dependencies/integration:** Coupled to Clang’s source-manager serialization in JSON dumps and to `gen_ast_dump_json_test.py`-generated checks. Demonstrates how macro-origin info is surfaced for tooling consumers.
- **Risks/study notes:** Very sensitive to source-location formatting and scratch-space behavior. Useful when studying AST JSON consumers that need precise macro provenance instead of only final token locations.
