# Research: sources/llvm-project/clang/test/Lexer/minimize_source_to_dependency_directives_utf8bom.c

Source group: `group-005836-e5a8f6fca53e`
Grouped report: `Docs/researches/groups/group-005836-e5a8f6fca53e_research.md`

## `sources/llvm-project/clang/test/Lexer/minimize_source_to_dependency_directives_utf8bom.c`
- Purpose/integration: tests minimized-source generation from a UTF-8 BOM-prefixed file, using an external input and BOM verification via shell tools.
- Risks/study notes: ensures BOM stripping does not break directive detection; dependency minimization must start after encoding-marker handling.
