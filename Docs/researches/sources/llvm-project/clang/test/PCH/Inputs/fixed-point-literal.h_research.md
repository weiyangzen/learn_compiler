# Research: sources/llvm-project/clang/test/PCH/Inputs/fixed-point-literal.h

Source group: `group-006018-3f292ff1ab60`
Grouped report: `Docs/researches/groups/group-006018-3f292ff1ab60_research.md`

## `sources/llvm-project/clang/test/PCH/Inputs/fixed-point-literal.h`
Purpose: fixed-point literal fixture. Important symbols are `sf`, `f`, and `la` with `_Fract` / `_Accum` literal suffixes. Dependencies/integration: target-independent AST storage/printing of fixed-point literals via PCH. Risk/study note: literal semantics are easy to lose if only token text, not semantic value, is serialized.
