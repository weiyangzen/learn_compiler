# Research: sources/llvm-project/clang/unittests/Format/FormatTestSelective.cpp

Source group: `group-006121-100ad9043a59`
Grouped report: `Docs/researches/groups/group-006121-100ad9043a59_research.md`

## `sources/llvm-project/clang/unittests/Format/FormatTestSelective.cpp`
- Purpose: validates selective/range-based formatting, where only a requested region should be reformatted while surrounding code remains mostly untouched.
- Important symbols: `FormatTestSelective::format(Code, Offset, Length)` builds a single `tooling::Range`, calls `reformat(Style, ...)`, requires `Status.FormatComplete`, and applies replacements; mutable fixture field `Style` is altered per scenario.
- Configuration under test: many style switches are probed in localized formatting mode, including `ColumnLimit`, `AllowShortIfStatementsOnASingleLine`, `AlignEscapedNewlines`, `UseTab`, `IndentWidth`, `CompactNamespaces`, `NamespaceIndentation`, `FixNamespaceComments`, `IndentPPDirectives`, and JavaScript quote rewriting.
- Dependencies: `FormatTestUtils.h` for style helpers, `clang/Format/Format.h`, LLVM debug support, and `gtest`.
- Integration role: guards the formatter’s “format only what changed” workflow used by editors/IDE integrations, especially line triggering on offsets/newlines, indent propagation, macro handling, comments, brace reindentation, and stopping at scope boundaries.
- Risks and study notes: many assertions encode intentionally imperfect but practical behavior; comments flag possible bugs, especially around formatting adjacent PP lines and scope spillover. This file is useful for understanding the formatter’s region-growth heuristics more than full-file formatting rules.
