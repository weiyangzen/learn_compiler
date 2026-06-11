# Research: sources/llvm-project/clang/lib/Analysis/CFGStmtMap.cpp

Source group: `group-004844-446e6188af78`
Grouped report: `Docs/researches/groups/group-004844-446e6188af78_research.md`

## `sources/llvm-project/clang/lib/Analysis/CFGStmtMap.cpp`
- Purpose: builds a lookup from AST `Stmt*` to the `CFGBlock*` that contains it, with ancestor fallback through a `ParentMap`.
- Important symbols: `CFGStmtMap::getBlock()` walks `ParentMap::getParentIgnoreParens()` until it finds a mapped statement; the constructor populates `M` from block CFG statements, block labels, and terminators.
- Dependencies: relies on `ParentMap`, `CFG`, `CFGElement`/`CFGStmt`, and block label/terminator accessors.
- Integration role: gives later analyses a stable bridge from arbitrary AST nodes back to CFG placement, even when the exact node was not inserted as a block-level statement.
- Risks/limitations: mapping precision depends on what `CFGBuilder` chose to materialize as CFG statements; ancestor fallback can collapse a query onto a surrounding statement rather than an exact node.
- Study notes: terminators intentionally overwrite prior mappings, so a statement used both as an element elsewhere and as a block terminator resolves to the terminator block.
