# Research: sources/llvm-project/lldb/source/Plugins/SymbolFile/DWARF/DebugNamesDWARFIndex.cpp

## Purpose
`DebugNamesDWARFIndex.cpp` implements a DWARF v5 `.debug_names` accelerator-table-backed index. It uses `.debug_names` for fast candidate discovery while maintaining a `ManualDWARFIndex` fallback for units or query forms not fully covered by the accelerator table.

## Important APIs/data structures
Implemented APIs include `Create`, `GetUnits`, `GetTypeUnitSignatures`, `GetForeignTypeUnit`, `GetNonSkeletonUnit`, `GetDIE`, `ProcessEntry`, lookup methods for globals, types, namespaces, functions, Objective-C classes, type queries, and `Dump`. Helper routines compare `.debug_names` parent chains against query contexts.

## Control flow
`Create` constructs LLVM `DWARFDebugNames`, extracts it, and stores the backing data because LLVM holds non-owning references. The constructor seeds `m_fallback` with unit offsets and type signatures already covered by `.debug_names`, producing a partial manual fallback.

Lookups iterate `equal_range` entries or full name indexes for regex queries, filter by DWARF tag, resolve entries to DIEs, and call callbacks. Foreign type-unit handling distinguishes `.dwo` and `.dwp`: `.dwo` can use the unit's split symbol file directly, while `.dwp` validates DWO names because identical type signatures may appear in multiple source DWO files. Parent-chain queries use `IDX_parent` when present and fall back to full DIE context checks when absent.

## Dependencies
The file depends on `DebugNamesDWARFIndex.h`, `DWARFDebugInfo`, `DWARFDeclContext`, `LogChannelDWARF`, `SymbolFileDWARFDwo`, LLDB `Module`, `RegularExpression`, `Stream`, and LLVM `DWARFDebugNames`.

## Integration points
`SymbolFileDWARF` can choose this index when `.debug_names` is available. `ManualDWARFIndex` fills gaps. `DWARFUnit` and `DWARFTypeUnit` provide DIE resolution and split-DWARF type-unit handling.

## Risks
Accelerator tables can be incomplete, corrupt, or stale relative to debug info; invalid DIE offsets report module modification errors. Parent information is optional, so performance can degrade to fallback filtering. Foreign type-unit matching in `.dwp` is delicate because signatures alone are insufficient.

## Test/build signals
Tests should cover `.debug_names` extraction, regex and exact lookups, parent-chain acceleration, missing `IDX_parent`, foreign type units in `.dwo` and `.dwp`, fallback indexing, stale offsets, and duplicate function entries.
