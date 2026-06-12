# Research: sources/llvm-project/lldb/include/lldb/Target/CoreFileMemoryRanges.h

## Purpose
`CoreFileMemoryRanges.h` defines the memory-range container used to decide which address ranges should be saved into a core file and with which LLDB permission bits.

## Important APIs/Data Structures
`CoreFileMemoryRange` stores an `llvm::AddressRange` plus `lldb_permissions`. It implements equality, inequality, ordering by `(range, permissions)`, and a `Dump()` helper that formats `[start-end)`. `CoreFileMemoryRanges` derives from `RangeDataVector<lldb::addr_t, lldb::addr_t, CoreFileMemoryRange>` and adds `FinalizeCoreFileSaveRanges()`.

## Control Flow
Callers accumulate ranges in the inherited range-data vector. Before writing or consuming the final set, `FinalizeCoreFileSaveRanges` merges overlapping ranges while separating ranges by permissions. Formatting flows through `StreamString`.

## Dependencies
The header depends on `RangeMap`, `Status`, `StreamString`, and `llvm::AddressRanges`.

## Integration Points
This type is referenced by core-file save logic and by dynamic loader hooks such as `DynamicLoader::CalculateDynamicSaveCoreRanges`, where loader-specific data such as TLS ranges can be contributed.

## Risks
Permission-aware merging is important: merging ranges with different permissions would lose metadata, while failing to merge compatible ranges can bloat core-file output. `Dump()` reports only the address interval, so permission details require separate inspection.

## Test/Build Signals
Useful tests should add overlapping, adjacent, and differently-permissioned ranges, then validate `FinalizeCoreFileSaveRanges` output. Build signals include compatibility with `RangeDataVector` template expectations.
