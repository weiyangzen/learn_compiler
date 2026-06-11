# Research: sources/llvm-project/clang/test/SemaCXX/nonnull.cpp

Source group: `group-006075-0e2045f50a82`
Grouped report: `Docs/researches/groups/group-006075-0e2045f50a82_research.md`

## `sources/llvm-project/clang/test/SemaCXX/nonnull.cpp`
Checks `returns_nonnull` and `nonnull` diagnostics in templates and value-dependent code. `TS<I>` distinguishes value-dependent vs value-independent null returns; `Template::f` checks warning emission only for null passed to actually nonnull pointer-like calls. Integration is attribute-driven nullability diagnostics without overfiring in dependent contexts.
