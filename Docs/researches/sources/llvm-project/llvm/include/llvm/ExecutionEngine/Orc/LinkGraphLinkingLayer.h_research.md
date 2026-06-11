# Research: sources/llvm-project/llvm/include/llvm/ExecutionEngine/Orc/LinkGraphLinkingLayer.h

Source group: `group-006192-45a0cc750acb`
Grouped report: `Docs/researches/groups/group-006192-45a0cc750acb_research.md`

## `sources/llvm-project/llvm/include/llvm/ExecutionEngine/Orc/LinkGraphLinkingLayer.h`
- Purpose: concrete `LinkGraphLayer` that links graphs using JITLink and manages finalized allocations/resources/plugins.
- Important symbols: nested `Plugin` API, constructors with/without owned memory manager, `addPlugin` / `removePlugin`, `emit`, flags `OverrideObjectFlags` and `AutoClaimObjectSymbols`, `calculateDepGroups`, and resource-manager hooks.
- Dependencies / integration: central JITLink execution layer used under `ObjectLinkingLayer`; depends on `jitlink::JITLinkMemoryManager`, plugin pass configuration, and ORC resource tracking.
- Risks / study notes: both configuration flags trade correctness diagnostics for convenience/workarounds. Plugin lifecycle is subtle because removal only affects future links, while in-flight links retain shared pointers.
