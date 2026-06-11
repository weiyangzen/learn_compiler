# Research: sources/llvm-project/llvm/lib/CodeGen/OptimizePHIs.cpp

Source group: `group-006297-f6d05d29e448`
Grouped report: `Docs/researches/groups/group-006297-f6d05d29e448_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/OptimizePHIs.cpp`
Purpose: machine-function pass that removes degenerate PHI structures after legalization, specifically single-value PHI cycles and dead PHI-only cycles.

Important symbols/configuration: `OptimizePHIs::IsSingleValuePHICycle` recursively walks PHIs and copy chains, tracking a unique non-PHI source in `SingleValReg`; `IsDeadPHICycle` checks whether all uses stay inside a PHI cycle; `OptimizeBB` applies both transforms; statistics `NumPHICycles` and `NumDeadPHICycles` count wins.

Dependencies: relies on `MachineRegisterInfo` for defs/uses, `TargetInstrInfo` for pass setup only, and pass registration for both legacy and new PM.

Integration role: reduces useless SSA structure before later backend passes, improving register-pressure and simplifying PHI elimination.

Risks: recursion is capped at 16 PHIs, so larger/crazier cycles are intentionally ignored; copy-skipping only handles plain virtual-to-virtual copies with no subregs; after replacement it must clear kill flags on the surviving register because liveness changes.

Study notes: this is a targeted cleanup, not general PHI simplification. The interesting behavior is in how it tolerates cycles/chains while refusing ambiguous multiple-source cases.
