# Research: sources/llvm-project/clang/test/Lexer/cxx0x_raw_string_unterminated.cpp

Source group: `group-005835-295658e31750`
Grouped report: `Docs/researches/groups/group-005835-295658e31750_research.md`

## `sources/llvm-project/clang/test/Lexer/cxx0x_raw_string_unterminated.cpp`
Purpose: diagnostic test for mismatched raw-string delimiters. Important symbols/config: `R"foo(abc def)bar"` should emit `raw string missing terminating delimiter )foo"`. Dependencies/integration: focused lexer error message quality under `-E`. Risks/study notes: delimiter tracking must use the opening custom tag, not the closing one’s actual text.
