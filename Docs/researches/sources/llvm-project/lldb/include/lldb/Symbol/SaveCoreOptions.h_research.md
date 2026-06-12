# Research: sources/llvm-project/lldb/include/lldb/Symbol/SaveCoreOptions.h

## Purpose
`SaveCoreOptions.h` declares the configuration object for saving a process core file. It tracks plugin/style/output selection, target process, selected threads, selected memory regions, validation, and size estimation.

## Important APIs and Data Structures
`lldb_private::SaveCoreOptions` stores optional plugin name, optional output `FileSpec`, optional `SaveCoreStyle`, a `ProcessSP`, a set of thread IDs, and a `RangeVector` of memory ranges. Public setters/getters configure plugin name, style, output file, process, threads, and memory regions. Validation and planning APIs include `EnsureValidConfiguration`, `GetCoreFileMemoryRanges`, `GetMemoryRegionsToSave`, `GetThreadsToSave`, `GetCurrentSizeInBytes`, and `Clear`.

## Control Flow
Clients populate the options object, attach a process, optionally narrow threads and memory regions, validate the configuration, then ask for derived memory/thread selections and estimated byte size. `ClearProcessSpecificData` supports resetting process-dependent state when the process changes or the options are cleared.

## Dependencies
The header depends on core-file memory range planning, thread collection, file specs, range maps, `Status`, `ProcessSP`, `ThreadSP`, `MemoryRegionInfo`, LLVM `Expected`, and STL optional/string/unordered_set.

## Integration Points
This object bridges command/API configuration with corefile writer plugins. It integrates with process/thread models, memory region enumeration, plugin selection by name, and save-core style selection.

## Risks
Thread IDs are stored separately from `ThreadSP`, so stale IDs after process changes must be cleared correctly. Optional output/style/plugin fields require validation before writing. Memory range accumulation can produce overlapping or invalid regions unless implementation normalizes them. Size estimation can be expensive or fail if process memory metadata is unavailable.

## Test/Build Signals
Tests should cover valid and invalid configurations, process switching, thread add/remove/filter behavior, explicit memory region selection, style/plugin/output requirements, and size estimation error paths. Build signals include compatibility with `CoreFileMemoryRanges` and `ThreadCollection`.
