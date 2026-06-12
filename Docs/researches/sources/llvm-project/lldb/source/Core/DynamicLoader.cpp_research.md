# Research: sources/llvm-project/lldb/source/Core/DynamicLoader.cpp

## Purpose
`DynamicLoader.cpp` implements shared base behavior for dynamic loader plugins. It finds plugin instances, coordinates loaded/unloaded module sections, locates or creates modules by path/UUID/address, reads modules from process memory as a fallback, and forwards OS-plugin loading to the process.

## Important APIs/Data Structures
- `DynamicLoader::FindPlugin` selects a named dynamic-loader plugin or iterates registered create callbacks.
- `GetStopWhenImagesChange` and `SetStopWhenImagesChange` proxy the process shared-library-event stop setting.
- `GetTargetExecutable` validates and refreshes the target executable module for live sessions while preserving core-file executable state.
- `UpdateLoadedSections`, `UpdateLoadedSectionsCommon`, `UnloadSections`, and `UnloadSectionsCommon` update target section load state.
- `FindModuleViaTarget` and `LoadModuleAtAddress` locate/create modules and assign load addresses.
- `LoadBinaryWithUUIDAndAddress` is the main binary-location workflow using UUID, name, address/slide, symbol lookup, download plugins, and memory-image fallback.
- `ReadUnsignedIntWithSizeInBytes`, `ReadPointer`, and `LoadOperatingSystemPlugin` are convenience helpers around `Process`.

## Control Flow
Plugin lookup tries a requested plugin with `force` set, otherwise iterates all registered callbacks. Module loading first tries target/shared-module lookup and UUID augmentation from the process. For UUID-based binary loading, the function optionally reads memory to discover a UUID, builds a `ModuleSpec`, searches LLDB's shared modules, asks symbol locator plugins for object and symbol files, optionally downloads object/symbol files, falls back to existing object paths, and finally can read a memory image if allowed. When a module is found, it ensures the target has an architecture, appends the module, sets its load address when requested, and broadcasts `ModulesDidLoad` when `notify` is true.

## Dependencies
The file depends on `Process`, `Target`, `Platform`, `Module`, `ModuleList`, `ModuleSpec`, `PluginManager`, `Progress`, `Section`, `ObjectFile`, `FileSystem`, `MemoryRegionInfo`, UUID/path utilities, and dynamic-loader logging.

## Integration Points
Platform-specific dynamic-loader plugins subclass this base and call these helpers when processing loader state. Symbol locator and downloader plugins participate through `PluginManager`. Targets receive module-list and section-load updates. Processes provide memory reads, UUID lookup, live/core-session distinction, and OS-plugin loading.

## Risks
The loading path has many fallbacks; incorrect UUID, stale file paths, or missing symbol files can select a suboptimal module while still appearing successful. Core-file and live-session behavior intentionally differ, especially for executable refresh and memory-image fallback. `UnloadSectionsCommon` asserts that unloaded modules have section lists. User-facing error output only appears in selected `force_symbol_search` paths, while other failures are logged. Address values can represent absolute addresses or offsets/slides, so callers must pass `value_is_offset` correctly.

## Test/Build Signals
Tests should cover plugin selection, executable refresh when UUIDs differ or files change, section load/unload updates, module lookup by target path and process-provided UUID, core-file memory module loading, UUID-based symbol/object lookup, downloader fallback, load-address setting for address versus slide, notification behavior, and pointer/integer memory read errors. Build coverage requires plugin-manager, process, target, module, and symbol-locator APIs.
