# Research: sources/llvm-project/llvm/lib/CodeGen/GlobalISel/LoadStoreOpt.cpp

Source group: `group-006281-4d1f3749a75b`
Grouped report: `Docs/researches/groups/group-006281-4d1f3749a75b_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/GlobalISel/LoadStoreOpt.cpp`
- Purpose: implements a generic MIR memory optimization pass that merges adjacent stores and recognizes “wide value split into trunc-stores” patterns.
- Important symbols: `NumStoresMerged`, `MaxStoreSizeToForm`, `GISelAddressing::getPointerInfo`, `aliasIsKnownForLoadStore`, `instMayAlias`, `StoreMergeCandidate`, `mergeStores`, `doSingleStoreMerge`, `mergeTruncStore`, `initializeStoreMergeTargetInfo`, `isLegalOrBeforeLegalizer`.
- Dependencies: `AliasAnalysis`, `MemoryLocation`, `GenericMachineInstrs`, `LegalizerInfo`, `TargetLowering`, `MachineIRBuilder`, `Utils`, `DataLayout`; legality checks are target- and address-space-sensitive.
- Integration role: runs as a `MachineFunctionPass` in GlobalISel, querying legal store widths before creating widened stores and emitting optimization remarks for successful merges.
- Risks: adjacent-store merging currently only succeeds for constant payloads; alias analysis is intentionally conservative around atomics, scalable sizes, and nontrivial addressing; trunc-store search is bounded (`MaxInstsToCheck = 10`) and block-local, so it misses longer-distance opportunities.
- Study notes: there are really two optimizers here: bottom-up candidate grouping for plain adjacent stores, and pattern matching for trunc/shift sequences; both rely on `GStore`/`GLoadStore` wrappers and MMO metadata staying precise.
