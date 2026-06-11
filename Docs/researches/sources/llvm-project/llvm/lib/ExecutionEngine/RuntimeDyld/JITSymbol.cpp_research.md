# Research: sources/llvm-project/llvm/lib/ExecutionEngine/RuntimeDyld/JITSymbol.cpp

Source group: `group-006338-be06e308a925`
Grouped report: `Docs/researches/groups/group-006338-be06e308a925_research.md`

## `sources/llvm-project/llvm/lib/ExecutionEngine/RuntimeDyld/JITSymbol.cpp`
Purpose: implements symbol-flag derivation utilities and legacy resolver behavior for RuntimeDyld/JIT APIs.

Important symbols/configuration:
- `JITSymbolFlags::fromGlobalValue`, `fromSummary`, `fromObjectSymbol` translate IR/module-summary/object symbol properties into JIT-facing flags (`Weak`, `Common`, `Exported`, `Callable`).
- `ARMJITSymbolFlags::fromObjectSymbol` derives the ARM `Thumb` bit from object flags.
- `LegacyJITSymbolResolver::lookup` tries `findSymbolInLogicalDylib` first, then `findSymbol`.
- `getResponsibilitySet` decides which weak/common symbols this object must define.

Dependencies/integration:
- Depends on IR classes (`Function`, `GlobalAlias`, `GlobalValue`, summaries) and object-layer `SymbolRef`.
- `fromObjectSymbol` is consumed by `RuntimeDyldImpl::getJITSymbolFlags`.
- Resolver helpers bridge old synchronous symbol lookup APIs into RuntimeDyld’s callback-based resolver interface.

Risks:
- `fromGlobalValue` assumes named globals; anonymous values assert.
- `ARMJITSymbolFlags::fromObjectSymbol` fatal-errors on `getFlags()` failure instead of returning `Error`.
- The exported/non-exported decision includes target `DataLayout` linker-private prefix handling; easy to miss when debugging visibility.

Study notes:
- This file is the policy layer for symbol strength/export/callability classification across IR and object worlds.
- The “responsibility set” logic is central to how weak/common definitions are de-duplicated during load.
