# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/R600EmitClauseMarkers.cpp

Source group: `group-006452-d370a8f1b00d`
Grouped report: `Docs/researches/groups/group-006452-d370a8f1b00d_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/R600EmitClauseMarkers.cpp`
- Purpose: inserts `CF_ALU` / `CF_ALU_PUSH_BEFORE` markers around ALU instruction groups for R600 hardware clause formation.
- Important symbols: `OccupiedDwords`, `isALU`, `getAccessedBankLine`, `SubstituteKCacheBank`, `canClauseLocalKillFitInClause`, `MakeALUClause`, `runOnMachineFunction`.
- Dependencies: `R600InstrInfo`, `R600Defines.h`, subtarget clause limits, KCache bank/line encoding assumptions, machine-pass infrastructure.
- Integration role: early clause-formation pass that prepares ALU instructions for later merging/finalization and pre-assigns KCache references into `KC0`/`KC1` register classes.
- Risks/study notes: clause sizing counts literals and expanded LDS-return instructions, so logical instruction count differs from machine clause occupancy; KCache substitution both checks legality and rewrites source registers; the pass assumes kill flags and local-register liveness patterns that later passes must preserve.
