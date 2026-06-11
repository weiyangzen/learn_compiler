# Research: sources/llvm-project/llvm/lib/Target/AArch64/AArch64MacroFusion.cpp

Source group: `group-006405-e3eedcee3c52`
Grouped report: `Docs/researches/groups/group-006405-e3eedcee3c52_research.md`

## `sources/llvm-project/llvm/lib/Target/AArch64/AArch64MacroFusion.cpp`
- Purpose: defines AArch64 macro-fusion predicates for the machine scheduler DAG mutation, keeping fuse-friendly instruction pairs adjacent.
- Important symbols/config: a set of pattern predicates model microarchitectural fusion opportunities: arithmetic+`Bcc`, arithmetic+`CBZ/CBNZ`, AES pairs, crypto+`EOR`, `ADRP+ADD`, literal materialization (`MOVZ/MOVK`), address-gen+load/store, compare+`CSEL`/`FCSEL`/`CSET`, arithmetic-logic chaining, and `(A±B)±1`. `shouldScheduleAdjacent` dispatches these predicates based on subtarget feature bits like `hasCmpBccFusion`, `hasFuseAES`, `hasFuseAddress`, etc.
- Dependencies: `AArch64Subtarget`, `AArch64InstrInfo`, generic `MacroFusion` infrastructure, and scheduler mutation APIs.
- Integration role: target-specific scheduler heuristic generator; `createAArch64MacroFusionDAGMutation()` hands the predicate to LLVM’s generic macro-fusion DAG mutation builder.
- Risks: correctness is mostly performance-facing, but predicates are detail-sensitive: many reject shifted/extended-register forms or require specific destination registers (`WZR/XZR`). Overly broad matches could hurt scheduling; overly narrow matches lose fusion opportunities.
- Study notes: the file is organized as a library of pair predicates. Each predicate is readable in isolation, and comments usually describe the intended fused pattern directly.
