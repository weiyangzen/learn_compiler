# Research: sources/llvm-project/clang/test/Lexer/case-insensitive-include-win.c

Source group: `group-005835-295658e31750`
Grouped report: `Docs/researches/groups/group-005835-295658e31750_research.md`

## `sources/llvm-project/clang/test/Lexer/case-insensitive-include-win.c`
Purpose: Windows-host-only test for case-mismatch diagnostics on forced includes using real paths. Important symbols/config: `%clang_cl /FI \\?\%{t:real}.dir\FOO.h /WX` should emit a non-portable path error. Dependencies/integration: relies on Windows real-path casing behavior and `clang_cl` forced-include handling. Risks/study notes: comments explain substitute-drive path differences; real-path resolution is required for correct comparison.
