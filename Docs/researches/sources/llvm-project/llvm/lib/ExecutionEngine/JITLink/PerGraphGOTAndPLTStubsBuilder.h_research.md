# Research: sources/llvm-project/llvm/lib/ExecutionEngine/JITLink/PerGraphGOTAndPLTStubsBuilder.h

Source group: `group-006333-b422aeded87a`
Grouped report: `Docs/researches/groups/group-006333-b422aeded87a_research.md`

## `sources/llvm-project/llvm/lib/ExecutionEngine/JITLink/PerGraphGOTAndPLTStubsBuilder.h`
Defines a CRTP utility that scans a single `LinkGraph`, creates per-graph GOT entries / PLT stubs lazily, and rewrites edges through builder-implementation hooks. The contract is `isGOTEdgeToFix`, `fixGOTEdge`, `isExternalBranchEdge`, `fixPLTEdge`, `createGOTEntry`, and `createPLTStub`; caching is keyed by `orc::SymbolStringPtr`. Dependencies are only core JITLink graph APIs and LLVM debug logging. Risks/study notes: it intentionally duplicates entries across graphs for teardown isolation, assumes named targets for GOT/stub creation, and builds a fixed worklist up front to avoid iterating newly-added blocks.
