# Research: sources/llvm-project/clang/test/OpenMP/debug_task_shared.c

Source group: `group-005847-492f56704025`
Grouped report: `Docs/researches/groups/group-005847-492f56704025_research.md`

## `sources/llvm-project/clang/test/OpenMP/debug_task_shared.c`
- Purpose: regression test for debug info on `#pragma omp task` shared variables, specifically that task context fields get `dbg_declare` entries only under richer debug modes.
- Important symbols/config: `foo`, `main`, macro-gated `SHARED`, `CHECK` vs `NEG` prefixes, `-debug-info-kind={constructor,limited,line-*}`. The key IR target is internal task entry `@.omp_task_entry`.
- Dependencies: Clang OpenMP lowering, LLVM debug metadata (`!DILocalVariable`, `DW_OP_plus_uconst`, `DW_OP_deref`), `FileCheck`, x86 registered target.
- Integration role: validates mapping from task shared clause capture layout to debug metadata offsets for `share1/2/3`.
- Risks/study notes: this is layout-sensitive; capture order and offset checks (`0/8/16`) will fail if task context packing changes. Negative checks ensure reduced debug modes do not accidentally emit full variable locations.
