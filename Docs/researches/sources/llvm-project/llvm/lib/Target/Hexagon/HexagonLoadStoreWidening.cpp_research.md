# Research: sources/llvm-project/llvm/lib/Target/Hexagon/HexagonLoadStoreWidening.cpp

Source group: `group-006513-33bd2c5fad22`
Grouped report: `Docs/researches/groups/group-006513-33bd2c5fad22_research.md`

## `sources/llvm-project/llvm/lib/Target/Hexagon/HexagonLoadStoreWidening.cpp`
- Purpose: combines adjacent narrow Hexagon memory ops into fewer wide loads/stores to reduce store queue pressure, packet count, and cycles.
- Important symbols/config: `HexagonLoadStoreWidening` helper with `WideningMode {Store, Load}`, `MaxWideSize = 8`, `ProcessedInsts`, CLI knob `max-bb-size-for-load-store-widening`; public passes `HexagonStoreWidening` and `HexagonLoadWidening`.
- Core mechanics: `handledInstType` filters supported opcodes; `createGroups`/`createGroup` build reorderable same-base groups; `areAdjacent` and `selectInsts` enforce adjacency/alignment/power-of-two-size rules; `createWideStores`/`createWideLoads` synthesize replacement MIR; `replaceInsts` inserts new code at load/store-specific positions.
- Dependencies: `AliasAnalysis`, `MachineMemOperand`, Hexagon opcode helpers, register classes, `BuildMI`, and post-inc/addasl-specific addressing knowledge.
- Integration role: late MIR peephole/combining pass that preserves AA and operates per basic block independently.
- Risks: many target-specific assumptions are hard-coded, especially around post-increment, addasl forms, alignment, imm ranges, and group reorderability; load widening is intentionally limited to 32-bit loads; mis-modeled aliasing or kill flags could silently change semantics.
- Study notes: verify how `widenLoadStoreAddAsl` interacts with copy chains and subregister classes, and how new memoperands/kill flags are preserved after widening.
