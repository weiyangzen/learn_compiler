# Research: sources/llvm-project/clang/include/clang/AST/CommentCommands.td

Source group: `group-004764-6df1596cacb2`
Grouped report: `Docs/researches/groups/group-004764-6df1596cacb2_research.md`

## `sources/llvm-project/clang/include/clang/AST/CommentCommands.td`
- Purpose: TableGen source of truth for supported documentation commands and their semantic flags.
- Important symbols: declarative bases such as `InlineCommand`, `BlockCommand`, `VerbatimBlockCommand`, `VerbatimLineCommand`, `PropertyCommand`, plus the large `def` inventory for Doxygen and HeaderDoc commands.
- Dependencies: consumed by a TableGen backend that must emit the command list / builtin `CommandInfo` tables referenced elsewhere.
- Integration role: drives generated command IDs, names, and behavior flags used across `CommandTraits`, lexer, parser, and sema.
- Risks: comments already note semantic mismatches (`internal`/`parblock` are “actually not verbatim blocks”, `link` conflict note, special lexer handling for `f$`/`f(`/`f[`/`f{`); changing names/flags impacts parsing behavior repo-wide.
- Study notes: `multiclass VerbatimBlockCommand` encodes begin/end command pairs; `NumArgs` is only generic metadata and `\param` / `\tparam` are explicitly handled elsewhere.
