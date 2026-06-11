# Research: sources/llvm-project/llvm/lib/ExecutionEngine/Orc/LinkGraphLinkingLayer.cpp

Source group: `group-006336-c53b5633a1e4`
Grouped report: `Docs/researches/groups/group-006336-c53b5633a1e4_research.md`

## `sources/llvm-project/llvm/lib/ExecutionEngine/Orc/LinkGraphLinkingLayer.cpp`
- Purpose: ORC layer that takes `jitlink::LinkGraph` objects through JITLink, wires them to `MaterializationResponsibility`, plugin callbacks, symbol lookup, dependency tracking, and finalized allocation ownership.
- Important symbols/config: `LinkGraphLinkingLayer::JITLinkCtx` is the core bridge to `JITLinkContext`; `getJITSymbolPtrForSymbol` adjusts ARM/Thumb callable symbol addresses; `calculateDepGroups` builds `SymbolDepGroup`s from block/symbol dependencies using `BlockDepInfo`, `GraphTraits`, and SCC condensation.
- Dependencies: Uses `JITLinkMemoryManager`, `ExecutionSession`, `MaterializationResponsibility`, `JITDylib` link order, `jitlink` symbols/blocks/edges, and plugin hooks (`notifyMaterializing`, `modifyPassConfig`, `notifyEmitted`, resource notifications).
- Integration role: `emit` builds a `JITLinkCtx`, runs plugin materialization hooks, and calls `link`. During linking it claims weak/common symbols, marks responsibility symbols live, validates resolved symbol sets against `MR->getSymbols()`, registers symbol dependence groups, and records/deallocates finalized memory by `ResourceKey`.
- Risks: symbol validation is strict and will hard-fail on missing or extra definitions; `AutoClaimObjectSymbols` can expand the materialization interface mid-flight; dependency grouping logic is subtle and depends on block/SCC correctness; `handleTransferResources` notes `DenseMap` growth can invalidate references; ARM Thumb address LSB manipulation assumes callable/thumb invariants.
- Study notes: read `notifyResolved`, `modifyPassConfig`, and `calculateDepGroups` together; the file’s main value is not raw linking but post-link ORC bookkeeping and precise dependency emission for resource tracking.
