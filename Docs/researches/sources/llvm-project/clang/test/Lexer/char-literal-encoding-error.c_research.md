# Research: sources/llvm-project/clang/test/Lexer/char-literal-encoding-error.c

Source group: `group-005835-295658e31750`
Grouped report: `Docs/researches/groups/group-005835-295658e31750_research.md`

## `sources/llvm-project/clang/test/Lexer/char-literal-encoding-error.c`
Purpose: encoding-error test using a source file intentionally saved as ISO-8859-1. Important symbols/config: narrow `'�'` only warns, while `u'�'`, `U'�'`, `L'�'` error; `static_assert` checks the narrow literal preserves raw byte value `0xE9`. Dependencies/integration: validates source decoding, literal typing, and multi-character constant formation under misencoded input. Risks/study notes: editing the file in UTF-8 breaks the test.
