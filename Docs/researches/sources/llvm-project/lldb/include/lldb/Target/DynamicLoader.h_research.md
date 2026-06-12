# Research: sources/llvm-project/lldb/include/lldb/Target/DynamicLoader.h

## Purpose
`DynamicLoader.h` defines LLDB's plugin interface for tracking images loaded into a process. Dynamic loader plugins coordinate module discovery, load-address updates, shared-cache metadata, trampoline stepping, TLS lookup, and core-file range contributions.

## Important APIs/Data Structures
`DynamicLoader` derives from `PluginInterface` and stores a raw `Process *m_process`. Major APIs include `FindPlugin`, `DidAttach`, `DidLaunch`, `ProcessDidExec`, `GetStopWhenImagesChange`, `GetStepThroughTrampolinePlan`, `FindEquivalentSymbols`, `CanLoadImage`, `AlwaysRelyOnEHUnwindInfo`, `GetThreadLocalData`, `LoadModuleAtAddress`, `LoadBinaryWithUUIDAndAddress`, `GetSharedCacheInformation`, `IsFullyInitialized`, `GetStartAddress`, and `CalculateDynamicSaveCoreRanges`.

Protected helpers include `FindModuleViaTarget`, `GetTargetExecutable`, `UpdateLoadedSections`, `UnloadSections`, section-list access, pointer/integer memory reads, and `LoadOperatingSystemPlugin`.

## Control Flow
After attach or launch, process code calls `DidAttach` or `DidLaunch` on the selected plugin. Loader events update modules and section load addresses, usually followed by target module notifications. Breakpoints inside loader machinery use `GetStopWhenImagesChange` to decide whether to stop. Binary loading can proceed by path/address or by UUID/address, with optional memory-image fallback.

## Dependencies
The header depends on `Address`, `PluginInterface`, `CoreFileMemoryRanges`, `FileSpec`, `Status`, `UUID`, LLDB defines/enums/types, and forward declarations for modules, symbols, sections, process, and threads.

## Integration Points
It is central to `Process`, `Target` module lists, breakpoint resolution, unwinding, TLS access, operating-system plugins, core-file saving, and platform binary setup.

## Risks
Loader state may be observed before full initialization on some platforms. Incorrect section load-address updates break symbolication and breakpoints. UUID-based searches can be expensive, and memory-image fallback can be slow or incomplete. The raw process pointer assumes the plugin lifetime is tied to the process.

## Test/Build Signals
Tests should cover launch, attach, exec detection, image load/unload notifications, trampoline stepping, shared-cache reporting, TLS lookup, and core range calculation. Concrete plugins must implement the pure virtual attach/launch/trampoline/load-safety methods.
