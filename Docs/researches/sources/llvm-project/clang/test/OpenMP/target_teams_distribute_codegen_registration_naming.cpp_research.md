# Research: sources/llvm-project/clang/test/OpenMP/target_teams_distribute_codegen_registration_naming.cpp

Source group: `group-005944-e537cf4130a1`
Grouped report: `Docs/researches/groups/group-005944-e537cf4130a1_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_teams_distribute_codegen_registration_naming.cpp`
Purpose: verifies naming of generated offload entry functions for `target teams distribute`, especially when regions appear directly in a function and inside a lambda nested under `parallel`.

Important symbols/configuration:
- Central function is `nested(int a)`.
- FileCheck captures `[[NNAME]]` for the enclosing function, `[[LNAME]]` for the lambda helper, `[[PNAME]]` for the parallel outlined function, and two offload regions with line-derived suffixes `l[[T1L]]`/`l[[T2L]]`.
- Host/device and PCH runs are repeated for PPC and i386; `SIMD-ONLY*` ensures no OpenMP runtime/offload emission.

Dependencies/integration role:
- Covers the interaction between lambda lowering, OpenMP outlining, and offload name construction.
- Confirms `!omp_offload.info` records the enclosing function name `[[NNAME]]` rather than the lambda helper name.

Risks:
- Sensitive to any change in lambda naming, outlining strategy, or metadata policy.
- Line-number suffixes are intentionally captured; edits above pragmas can require check updates.

Study notes:
- The first offload region is directly in `nested`; the second is inside `parallel` inside the lambda, which distinguishes outer symbol naming from outlined helper naming.
- Device-side `TCHECK` ensures the same naming contract is preserved in target IR.
