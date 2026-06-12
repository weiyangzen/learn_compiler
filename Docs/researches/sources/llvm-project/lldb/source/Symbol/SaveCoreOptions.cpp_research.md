# Research: sources/llvm-project/lldb/source/Symbol/SaveCoreOptions.cpp

## Purpose
`SaveCoreOptions.cpp` stores and validates user/process options for saving a core file. It tracks the selected save-core plugin, output path, style, process, optional thread subset, and extra memory regions, then asks the process to calculate final core-file ranges and size.

## Important APIs/Data Structures
- `SetPluginName` validates names against `PluginManager::GetSaveCorePluginNames()`.
- `SetProcess`, `AddThread`, `RemoveThread`, `ShouldThreadBeSaved`, and `GetThreadsToSave` manage process/thread selection.
- `AddMemoryRegionToSave` inserts combined memory ranges into `m_regions_to_save`.
- `EnsureValidConfiguration` checks cross-option constraints.
- `GetMemoryRegionsToSave` and `GetCurrentSizeInBytes` call `Process::CalculateCoreFileSaveRanges`.

## Control Flow
Setting a null process clears process-specific data and resets the process pointer. Setting a different valid process clears thread selections before storing it. Adding a thread either binds the options to that thread's process or rejects the thread if it belongs to another process. When computing ranges or size, the object first verifies that a process exists and that a full core is not requested with a thread subset, then delegates range calculation to the process.

## Dependencies
The file depends on `PluginManager`, `Process`, `Thread`, `ThreadList`, `MemoryRegionInfo`, `MemoryRanges`, `CoreFileMemoryRanges`, `FileSpec`, `Status`, and LLVM `Expected` error propagation.

## Integration Points
Save-core command handling can populate this object and then pass it to process/core writers. Plugin validation ties user-visible plugin names to registered object-file save-core providers. `Process::CalculateCoreFileSaveRanges` is the authoritative integration point for platform/process-specific memory selection.

## Risks
- Thread subset selection implicitly sets the process on first thread add; later mismatched threads are rejected.
- `GetThreadsToSave` pushes the result of `FindThreadByID` without filtering null thread shared pointers.
- `GetCurrentSizeInBytes` computes ranges once directly, then calls `GetMemoryRegionsToSave` and computes size from that second result; duplicated work can be expensive or inconsistent if process state changes.
- `ClearProcessSpecificData` currently clears only thread IDs; future process-specific fields must be added there.

## Test/Build Signals
Tests should cover invalid plugin names, clearing plugin/process settings, invalid process rejection, mixed-process thread rejection, full-core plus thread-subset validation, explicit memory-region combination, empty process errors, and size calculation over returned core ranges. Build signals include changed save-core plugin registration or process range-calculation signatures.
