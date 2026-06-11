# Research: sources/llvm-project/llvm/lib/Target/Hexagon/HexagonLiveVariables.h

Source group: `group-006513-33bd2c5fad22`
Grouped report: `Docs/researches/groups/group-006513-33bd2c5fad22_research.md`

## `sources/llvm-project/llvm/lib/Target/Hexagon/HexagonLiveVariables.h`
- Purpose: declares a Hexagon-specific `MachineFunctionPass` for liveness computation and incremental/local liveness maintenance at MIR level, including MBB renumbering and distance tracking.
- Important symbols: `UseDef_t`, `MBBUseDef_t`, `MIUseDef_t`, interval aliases, `HexagonLiveVariables`, `HLVComplete`, `recalculate`, `updateLocalLiveness`, `incrementalUpdate`, `constructUseDef`, `isLiveOut`, `isUsedWithin`, `isDefinedWithin`, `regenerateDistanceMap`.
- Dependencies: Hexagon target headers plus generic LLVM CodeGen MIR classes; implementation is hidden behind `std::unique_ptr<HexagonLiveVariablesImpl>`.
- Integration role: reusable backend analysis/state holder for later Hexagon MIR transforms that need accurate kill/use/def/live-out data or layout distances.
- Risks: API comments explicitly call `incrementalUpdate` “extremely fragile”; correctness depends on operand use/def flags already being accurate; interface suggests partial local updates can diverge from global truth if misused.
- Study notes: inspect the `.cpp` for how `MBBUseDef_t`/`MIUseDef_t` are populated, what `HLVComplete` actually guarantees, and how distance maps are consumed by scheduling/packetization-like passes.
