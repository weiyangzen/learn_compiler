# Research: sources/llvm-project/clang/test/OpenMP/taskloop_simd_misc_messages.c

Source group: `group-005983-9e87d6e8e9e6`
Grouped report: `Docs/researches/groups/group-005983-9e87d6e8e9e6_research.md`

## `sources/llvm-project/clang/test/OpenMP/taskloop_simd_misc_messages.c`
- Purpose: C-language syntax/diagnostic coverage for miscellaneous `taskloop simd` behavior and clause handling not isolated elsewhere.
- Important coverage: directive placement errors, missing loop body, protected-scope branch violations (`goto`/`return`), duplicate `nogroup`, non-identifier trailing tokens, `collapse`, `private`, `lastprivate`, `firstprivate`, loop variable type narrowing (`__int128`), `nontemporal`, and `order(concurrent)` version gating.
- Key symbols: focused helper functions like `test_no_clause`, `test_branch_protected_scope`, `test_collapse`, `test_private`, `test_lastprivate`, `test_firstprivate`, `test_loop_messages`, `test_nontemporal`.
- Dependencies: C front-end OpenMP parsing and expected diagnostics across 4.5/5.0/5.1.
- Integration role: Complements the C++-heavy tests by pinning C parsing and clause diagnostics for the same directive.
- Risks/study notes: Because this file covers many clauses shallowly, it is useful for smoke-testing parser recovery and version gating. The `nontemporal` and `order` blocks are particularly valuable for spec-evolution checks.
