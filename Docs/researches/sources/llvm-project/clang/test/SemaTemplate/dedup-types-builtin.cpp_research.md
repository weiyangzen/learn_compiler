# Research: sources/llvm-project/clang/test/SemaTemplate/dedup-types-builtin.cpp

Source group: `group-006093-2d5ca3b57d7e`
Grouped report: `Docs/researches/groups/group-006093-2d5ca3b57d7e_research.md`

## `sources/llvm-project/clang/test/SemaTemplate/dedup-types-builtin.cpp`
Purpose: tests Clang builtin `__builtin_dedup_pack`, mostly negative/diagnostic coverage plus a few dependent expansion success cases.

- Configuration: `%clang_cc1 %s -verify -Wno-c++20-extensions`.
- Important symbols: `TypeList`, `Dependent`, `Twice`, `__builtin_dedup_pack`, many unsupported-context probes (`DedupBases`, `dedup_params`, `InFriends`, `InUsingDecl`, `AlignAs`).
- Dependencies: Clang builtin template-pack machinery, not standard C++.
- Integration role: verifies canonical type deduplication and rejects unsupported expansion sites with stable diagnostics.
- Risks: builtin-specific and incomplete by design; many contexts intentionally say “not supported yet”.
- Study notes: the early `Dependent` / `Foo` cases establish canonical-type behavior, while later sections enumerate unsupported syntactic contexts for expansion.
