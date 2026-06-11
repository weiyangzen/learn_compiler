# Research: sources/llvm-project/llvm/include/llvm/CodeGen/GlobalISel/LoadStoreOpt.h

Source group: `group-006172-3f4f8428603e`
Grouped report: `Docs/researches/groups/group-006172-3f4f8428603e_research.md`

## `sources/llvm-project/llvm/include/llvm/CodeGen/GlobalISel/LoadStoreOpt.h`
- Purpose: declares a GlobalISel machine-function pass that merges generic loads/stores, especially consecutive stores, and also handles trunc-store combining.
- Important symbols: `LoadStoreOpt` pass, nested `StoreMergeCandidate`, `LegalStoreSizes`, `IsPreLegalizer`, and `InstsToErase`. `StoreMergeCandidate` tracks `BasePtr`, `CurrentLowestOffset`, candidate `Stores`, and deferred `PotentialAliases`.
- Address-analysis utilities: namespace `GISelAddressing` contains `BaseIndexOffset`, `getPointerInfo`, `aliasIsKnownForLoadStore`, and `instMayAlias`. These form the pass’s local alias/address reasoning layer.
- Important pass methods: `init`, `initializeStoreMergeTargetInfo`, `mergeBlockStores`, `mergeFunctionStores`, `mergeStores`, `doSingleStoreMerge`, `mergeTruncStore`, and legality gate `isLegalOrBeforeLegalizer`.
- Dependencies: uses `AliasAnalysis`, `MachineIRBuilder`, `MachineFunctionPass`, `MachineRegisterInfo`, `TargetLowering`, `LegalizerInfo`, and `LegalityQuery`. The pass clearly relies on both target legality information and alias reasoning.
- Integration role: runs on SSA-form generic MIR, likely before or around legalization depending on `IsPreLegalizer`. It attempts to create wider legal memory ops without breaking aliasing or target legality constraints.
- Risks: store merging is correctness-sensitive around aliasing, ordering, volatility, and legal wide type materialization. `PotentialAliases` indicates the algorithm is opportunistic and incremental rather than globally precise. Behavior can differ depending on whether legality tables are already available.
- Study notes: focus on the data model first: candidate formation by reverse scan, legality probing via `LegalStoreSizes`, then alias safety checks. The pass is narrow in scope but sits on subtle memory and legality invariants.
