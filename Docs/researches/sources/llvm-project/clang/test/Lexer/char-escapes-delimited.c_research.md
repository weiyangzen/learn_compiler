# Research: sources/llvm-project/clang/test/Lexer/char-escapes-delimited.c

Source group: `group-005835-295658e31750`
Grouped report: `Docs/researches/groups/group-005835-295658e31750_research.md`

## `sources/llvm-project/clang/test/Lexer/char-escapes-delimited.c`
Purpose: exhaustive test for delimited escapes (`\u{}`, `\x{}`, `\o{}`, `\N{}`) including C++23 extension diagnostics, range checks, invalid digits, concatenation boundaries, and named Unicode escapes. Important symbols/config: `ucn`, `hex`, `octal`, `concat`, `named`, `separators`, and `GH102218` each isolate a behavior; runs in both C and C++ modes, with trigraph variant too. Dependencies/integration: hits lexer, Unicode database lookup, character-literal typing, and diagnostic paths used even when the lexer is invoked with diagnostics disabled (format checking crash regression). Risks/study notes: this is one of the densest lexer conformance files in the set.
