# Research: sources/llvm-project/clang/test/Analysis/store-dump-orders.cpp

Source group: `group-005047-113b6c8ceb59`
Grouped report: `Docs/researches/groups/group-005047-113b6c8ceb59_research.md`

## `sources/llvm-project/clang/test/Analysis/store-dump-orders.cpp`
- Purpose: verifies deterministic ordering of regions/bindings in analyzer store dumps emitted by `clang_analyzer_printState()`.
- Important config/symbols: uses `debug.ExprInspection`; `FileCheck` assertions encode ordering rules: global internal/system clusters first, then locals alphabetically, default binding before direct bindings, and direct bindings sorted by offset.
- Dependencies/integration: the object layout of `Class` and `Member` drives expected offsets (`320`, `352`, `384`), so this also indirectly checks field-offset accounting in store serialization.
- Risks/study notes: brittle against store dump format or target/layout changes; the test is tightly coupled to current region clustering and textual JSON-like output.
