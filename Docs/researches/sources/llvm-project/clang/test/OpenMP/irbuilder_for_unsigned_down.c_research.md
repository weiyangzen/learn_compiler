# Research: sources/llvm-project/clang/test/OpenMP/irbuilder_for_unsigned_down.c

Source group: `group-005875-75276a7bd8a6`
Grouped report: `Docs/researches/groups/group-005875-75276a7bd8a6_research.md`

## `sources/llvm-project/clang/test/OpenMP/irbuilder_for_unsigned_down.c`
- Purpose: IRBuilder regression for a decreasing `unsigned` loop (`i -= 7`, condition `i > 33`).
- Important configuration: static schedule path with `__kmpc_for_static_init_4u`.
- Important symbols: `workshareloop_unsigned_down`; helpers use `ugt`, negative step storage (`-7`), and logical-to-physical mapping `start + (-7 * logical)`.
- Dependencies: unsigned comparison/arithmetic lowering for descending loops and OpenMP static scheduling runtime.
- Integration role: checks that IRBuilder flips the trip-count formula for descending unsigned loops and still schedules a forward logical induction variable.
- Risks: descending unsigned loops are easy to mishandle because the source step is negative but the logical schedule remains unsigned/nondecreasing.
- Study notes: this file is the main reference for reverse-direction canonicalization under OpenMP IRBuilder.
