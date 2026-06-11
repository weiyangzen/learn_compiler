# Research: sources/llvm-project/clang/test/OpenMP/declare_target_messages.cpp

Source group: `group-005848-8e1c4e85fa6e`
Grouped report: `Docs/researches/groups/group-005848-8e1c4e85fa6e_research.md`

## `sources/llvm-project/clang/test/OpenMP/declare_target_messages.cpp`
- Purpose: large sema/diagnostic matrix for `declare target` across OpenMP 4.5, 5.0/5.1, 5.2, and 6.0, including deprecated forms, clause legality, duplication/conflict rules, `device_type`, `indirect`, and new `local`.
- Important symbols/config: extensive `%clang_cc1 -verify=` matrix with version-specific prefixes; uses both host/device compilation and `-fopenmp-simd`; symbols include threadprivate vars, functions with host/nohost marking, nested `begin/end declare target`, templates, structs, locals, and cross-clause conflicts like `enter` vs `local`.
- Dependencies/integration: exercises parser, semantic state tracking, version gating via `_OPENMP`, and cross-declaration consistency rules; also checks “first use before declare target” warnings and unfinished-region EOF warnings.
- Risks/study notes: high-maintenance file because one parser wording change can affect many prefixes; good reference for exact version transitions, especially `to`→`enter` migration and new 6.0 `local` restrictions.
