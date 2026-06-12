# Research: sources/llvm-project/lldb/include/lldb/Target/MemoryRegionInfo.h

## Purpose
`MemoryRegionInfo.h` defines metadata for a process memory region, including address range, permissions, mapping state, name, flash/block attributes, tagging state, stack/shadow-stack flags, protection key, page size, and dirty pages.

## Important APIs/Data Structures
`MemoryRegionInfo` stores a `RangeType` and several `LazyBool` fields: readable, writable, executable, shared, mapped, flash, memory-tagged, stack memory, and shadow stack. It also stores `ConstString m_name`, block/page sizes, optional protection key, and optional dirty page vector.

APIs include getters/setters, `GetLLDBPermissions`, `SetLLDBPermissions`, equality operators, ordering helpers, `operator<<`, and `MemoryRegionInfos`, a forward-declarable vector wrapper. LLVM has a `format_provider<LazyBool>` specialization for textual or permission-style formatting.

## Control Flow
Process/platform memory-region queries populate instances. Consumers query flags directly or convert permissions to/from `lldb::Permissions` bitmasks. Sorting uses range base/order helpers. Dirty-page data is optional and only available when the remote stub provides it.

## Dependencies
The header depends on `<optional>`, `<vector>`, `ConstString`, `RangeMap`, and LLVM format providers.

## Integration Points
Memory region information feeds memory read/write validation, core-file range selection, memory tagging checks, protection-key permission overlays, stack detection, flash programming, and user-facing memory-region commands.

## Risks
`LazyBool` values may be unknown; consumers must not treat unknown as no without intent. Dirty page lists and page size can be unavailable. Protection-key and memory-tagged fields require architecture/process support and may be unset.

## Test/Build Signals
Tests should cover permission bit conversion, equality including all optional fields, ordering by range, LazyBool formatting, dirty-page optional handling, and tagged/protection-key field propagation.
