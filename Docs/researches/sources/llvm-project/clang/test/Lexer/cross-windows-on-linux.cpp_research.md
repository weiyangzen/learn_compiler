# Research: sources/llvm-project/clang/test/Lexer/cross-windows-on-linux.cpp

Source group: `group-005835-295658e31750`
Grouped report: `Docs/researches/groups/group-005835-295658e31750_research.md`

## `sources/llvm-project/clang/test/Lexer/cross-windows-on-linux.cpp`
Purpose: verifies that, without MS extensions, backslashes are not normalized to slashes on non-Windows. Important symbols/config: same include spelling as above, but expects file-not-found and cites the raw backslashed path. Dependencies/integration: unsupported on Windows/Cygwin because host filesystem behavior would mask the distinction. Risks/study notes: this is specifically about avoiding accidental portability changes in include parsing.
