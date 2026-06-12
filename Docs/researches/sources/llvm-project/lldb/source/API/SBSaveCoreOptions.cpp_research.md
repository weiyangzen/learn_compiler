# Research: sources/llvm-project/lldb/source/API/SBSaveCoreOptions.cpp

## Purpose
`SBSaveCoreOptions.cpp` implements public configuration for saving core files, including plugin name, style, output file, target process, selected threads, selected memory regions, and size estimation.

## Important APIs/data structures
`SBSaveCoreOptions` owns `lldb_private::SaveCoreOptions` in `m_opaque_up`. APIs include `SetPluginName`, `SetStyle`, `SetOutputFile`, getters for those fields, `SetProcess`, `GetProcess`, `AddThread`, `RemoveThread`, `AddMemoryRegionToSave`, `GetThreadsToSave`, `Clear`, `GetCurrentSizeInBytes`, `GetMemoryRegionsToSave`, and `ref`.

## Control flow
Setters delegate directly to `SaveCoreOptions`, returning `SBError` where validation can fail. Thread collection getter wraps the internal collection in a new `ThreadCollection`. Size estimation converts `llvm::Expected` failure into `SBError`. Memory region getter consumes errors and converts core memory ranges into `SBMemoryRegionInfoList` entries with mapped=true.

## Dependencies
Dependencies include `SaveCoreOptions`, `ThreadCollection`, `FileSystem`, `SBProcess`, `SBThread`, `SBThreadCollection`, `SBMemoryRegionInfo`, `SBMemoryRegionInfoList`, `SBFileSpec`, `SBError`, and `Utils::clone`.

## Integration points
These options are consumed by `SBProcess::SaveCore`, which validates process identity/stopped state and delegates to `PluginManager::SaveCore`.

## Risks
`GetMemoryRegionsToSave` silently consumes errors and returns an empty list. `AddMemoryRegionToSave` currently always returns success by design. Options can be configured for a different process, which `SBProcess::SaveCore` rejects.

## Test/build signals
Tests should cover plugin validation, output/style round-trips, process mismatch rejection through `SBProcess::SaveCore`, selected thread add/remove, region selection, size estimation errors, and clear. Build signals include `SaveCoreOptions` API changes.
