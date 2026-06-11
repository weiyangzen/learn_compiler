# Research: sources/llvm-project/clang/test/CIR/CodeGen/attr-weakref.c

Source group: `group-005053-504110f29ec5`
Grouped report: `Docs/researches/groups/group-005053-504110f29ec5_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/attr-weakref.c`
Purpose: verifies that an unreferenced `weakref` declaration does not force emission of either alias or target.

- Configuration: CIR, CIR-to-LLVM, and normal LLVM on `x86_64-unknown-linux-gnu`.
- Important symbols: `weakref_target`, `weakref_alias`, `unrelated`.
- Dependencies/integration: tests dead declaration filtering during symbol emission.
- Key behaviors: `weakref_alias` and its target must be completely absent when never referenced; only `unrelated` is emitted.
- Risks: sensitive to AST-to-IR reachability rules and symbol emission policy.
- Study notes: a negative test; the `NOT` checks are the point.
