# Research: sources/llvm-project/llvm/include/llvm/Analysis/ValueLatticeUtils.h

Source group: `group-006163-537902d015ad`
Grouped report: `Docs/researches/groups/group-006163-537902d015ad_research.md`

## `sources/llvm-project/llvm/include/llvm/Analysis/ValueLatticeUtils.h`
- **Purpose:** Declares eligibility checks for interprocedural value tracking across functions and globals.
- **Important symbols/configuration:** `canTrackArgumentsInterprocedurally(Function *F)`, `canTrackReturnsInterprocedurally(Function *F)`, `canTrackGlobalVariableInterprocedurally(GlobalVariable *GV)`.
- **Dependencies:** Only forward declarations for `Function` and `GlobalVariable`.
- **Integration role:** Shared policy helpers for data-flow analyses that want to propagate lattice facts across call boundaries or through globals.
- **Risks:** The criteria are intentionally restrictive: local linkage, no address-taken arguments/functions, exact definitions, non-`naked` returns, and globals used only by non-volatile loads/stores. Analyses depending on these helpers will simply refuse interprocedural tracking outside those cases.
- **Study notes:** This file is pure policy declaration; implementation details and exact scans are elsewhere. The comments describe the intended safety envelope clearly.
