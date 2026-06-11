# Research: sources/llvm-project/clang/test/Sema/format-strings-scanf.c

Source group: `group-006054-2cb2a6a25d76`
Grouped report: `Docs/researches/groups/group-006054-2cb2a6a25d76_research.md`

## `sources/llvm-project/clang/test/Sema/format-strings-scanf.c`
Purpose: broad scanf-format diagnostic matrix for specifiers, widths, length modifiers, promotions, scanlists, GNU extensions, conditional literals, and variadic wrappers. Important symbols/config: custom `scanf`-annotated declarations, `ssize_t`/`ptrdiff_t` helper typedef machinery, many `expected-warning` anchors, and `-Wformat-nonliteral`; integration role is a large regression suite for scanf parsing and argument type checking in Sema; risk/study note: this file encodes many edge-policy decisions, so small parser changes can cascade into many diagnostic shifts.
