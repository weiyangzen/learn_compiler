# Research: sources/llvm-project/clang/test/Lexer/case-insensitive-include-pr31836.sh

Source group: `group-005835-295658e31750`
Grouped report: `Docs/researches/groups/group-005835-295658e31750_research.md`

## `sources/llvm-project/clang/test/Lexer/case-insensitive-include-pr31836.sh`
Purpose: regression for very long Windows `\\?\` prefixed paths with case mismatch suggestion. Important symbols/config: shells an include of `\\\\?\\%t/Case-Insensitive-Include-Pr31836.h` and expects both file-not-found and non-portable-path diagnostics. Dependencies/integration: depends on shell-side setup and path spelling preservation inside diagnostics. Risks/study notes: long-path prefixes are easy to mishandle in normalization logic.
