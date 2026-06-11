# Research: sources/llvm-project/clang/test/SemaCXX/type-aware-new-constexpr.cpp

Source group: `group-006077-94f2e26d315d`
Grouped report: `Docs/researches/groups/group-006077-94f2e26d315d_research.md`

## `sources/llvm-project/clang/test/SemaCXX/type-aware-new-constexpr.cpp`
Purpose: verifies constant evaluation intentionally skips type-aware allocator resolution while runtime paths still use it. Important symbols: `S1`..`S4`, deleted/free typed operators `#1`..`#8`, `if consteval` branches, `do_dynamic_alloc`, and constant-expression uses in NTTP-like `Tag<...>`. Dependencies/integration: dual runs with and without `-fexperimental-new-constant-interpreter`; combines typed allocation extension with constexpr dynamic allocation semantics. Risks/study notes: this file documents a key design rule: consteval/constexpr allocation should use constant-evaluation semantics, not runtime typed allocation lookup.
