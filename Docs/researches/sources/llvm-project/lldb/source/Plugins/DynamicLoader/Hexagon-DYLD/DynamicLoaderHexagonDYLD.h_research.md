# Research: sources/llvm-project/lldb/source/Plugins/DynamicLoader/Hexagon-DYLD/DynamicLoaderHexagonDYLD.h

## Purpose
This header declares the Hexagon dynamic-loader plugin. The plugin watches the Hexagon runtime linker rendezvous state, maps loaded module sections, handles shared-library load/unload events, and provides TLS lookup support.

## Important APIs/data structures
`DynamicLoaderHexagonDYLD` derives from `lldb_private::DynamicLoader`. It exposes plugin registration, `CreateInstance`, attach/launch hooks, trampoline stepping, `CanLoadImage`, and `GetThreadLocalData`.

The main state fields are `m_rendezvous` for runtime-linker metadata, `m_load_offset`, `m_entry_point`, `m_dyld_bid` for the rendezvous breakpoint ID, and `m_loaded_modules`, a weak-module map to link-map addresses used by TLS lookup and unloading.

Protected helpers include `SetRendezvousBreakpoint`, `RendezvousBreakpointHit`, `RefreshModules`, `UpdateLoadedSections`, `UnloadSections`, `LoadAllCurrentModules`, `ComputeLoadOffset`, `GetEntryPoint`, `GetTargetExecutable`, and `FindRendezvousBreakpointAddress`.

## Control flow
The declared flow is attach-oriented: update/validate the executable, compute load offset, map current sections, load currently linked modules from rendezvous state, notify target module loads, and install a breakpoint on the runtime linker's debug-state function. Breakpoint hits refresh module state by comparing rendezvous additions and removals.

## Dependencies
The header depends on LLDB breakpoint callback context and `DynamicLoader` APIs, plus the local `HexagonDYLDRendezvous.h` parser. It uses standard map ownership semantics for weak module keys.

## Integration points
The plugin integrates with the target image list, section load/unload APIs, dynamic-loader breakpoint callbacks, trampoline stepping, and thread-local storage lookup. Its relationship with `HexagonDYLDRendezvous` is central: the plugin performs LLDB target updates, while the rendezvous object reads and diffs inferior linker structures.

## Risks
The design assumes `_rtld_debug_state` and `_rtld_debug` symbols are discoverable in the executable and that rendezvous structures match the parser. The weak-module map must stay synchronized with target images; stale entries can break TLS lookup. Launch handling is declared but implemented as empty in the paired source.

## Test/build signals
Build signals are successful inclusion with `HexagonDYLDRendezvous`. Runtime signals include creation for Hexagon triples, successful rendezvous breakpoint creation, `ModulesDidLoad` and `ModulesDidUnload` notifications after runtime linker events, section load addresses set for all loadable sections, and valid TLS addresses from `GetThreadLocalData`.
