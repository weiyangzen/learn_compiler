# Research: sources/llvm-project/clang/lib/Format/AffectedRangeManager.h

Source group: `group-004907-f862407214c1`
Grouped report: `Docs/researches/groups/group-004907-f862407214c1_research.md`

## `sources/llvm-project/clang/lib/Format/AffectedRangeManager.h`
Declares the formatter-side affected-range utility and its public surface: construct from `SourceManager` plus a copied `SmallVector<CharSourceRange, 8>`, then query/mark via `computeAffectedLines` and `affectsCharSourceRange`. Integration is local to formatting internals; the private helpers encode the real policy for token-range, empty-line, and per-line propagation. Study note: the header shows this class is deliberately state-light and range-driven, with the source-manager/range set fixed for the lifetime of one formatting pass.
