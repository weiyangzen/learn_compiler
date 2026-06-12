# Research: sources/llvm-project/lldb/include/lldb/API/SBSaveCoreOptions.h

## Purpose
`SBSaveCoreOptions` configures process core-file saving. It selects plugin/style/output file, process, threads, memory regions, and can report current estimated size.

## Important APIs/Data Structures
Methods include `SetPluginName`, `GetPluginName`, `SetStyle`, `GetStyle`, `SetOutputFile`, `GetOutputFile`, `SetProcess`, `GetProcess`, `AddThread`, `RemoveThread`, `AddMemoryRegionToSave`, `GetThreadsToSave`, `GetMemoryRegionsToSave`, `GetCurrentSizeInBytes`, `Clear`, and protected `ref()`. It wraps `SaveCoreOptionsUP`.

## Control Flow
Clients populate options, then pass them to `SBProcess::SaveCore`. The options object tracks selected threads/regions and output metadata.

## Dependencies
Includes `SBDefines.h`, `SBError.h`, `SBFileSpec.h`, `SBMemoryRegionInfoList.h`, `SBProcess.h`, and `SBThread.h`.

## Integration Points
Main integration is `SBProcess::SaveCore`; it also relies on memory-region and thread list APIs.

## Risks
Partial region/thread selections can produce cores unsuitable for later debugging. Plugin/style availability is platform-dependent, and size estimates may change as process memory changes.

## Test/Build Signals
Tests should cover default options, plugin/style validation, output file handling, selected thread/region persistence, clear behavior, and save-core success/failure paths.
