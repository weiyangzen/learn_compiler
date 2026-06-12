# Research: sources/llvm-project/lldb/source/Plugins/DynamicLoader/Hexagon-DYLD/DynamicLoaderHexagonDYLD.cpp

## Purpose
This file implements LLDB's `hexagon-dyld` plugin. It creates the plugin for Hexagon targets, maps executable and shared-library sections, watches `_rtld_debug_state`, refreshes modules from Hexagon rendezvous state, supports trampoline stepping, and resolves TLS addresses.

## Important APIs/data structures
`findSymbolAddress` scans the executable symtab for symbols such as `_rtld_debug_state` and `_rtld_debug`. `SetRendezvousBreakpoint` creates an internal shared-library-event breakpoint at `_rtld_debug_state`. `RefreshModules` uses `HexagonDYLDRendezvous` loaded/unloaded iterators to call `LoadModuleAtAddress`, `UnloadSections`, `ModulesDidLoad`, and `ModulesDidUnload`.

`m_loaded_modules` maps modules to link-map addresses. `GetThreadLocalData` combines that link-map address with `HexagonDYLDRendezvous::ThreadInfo` metadata, the thread pointer, and DTV slots to compute TLS block plus file offset.

## Control flow
`CreateInstance` accepts forced creation or Hexagon target triples. `DidAttach` obtains the target executable, computes a load offset, disables JIT, enables interpreted function calls, maps executable sections, loads current modules from rendezvous, sends a module-load notification, and sets the rendezvous breakpoint. `DidLaunch` is empty.

When the breakpoint fires, `RendezvousBreakpointHit` lazily resolves `_rtld_debug` if the rendezvous object is not yet valid, then calls `RefreshModules`. Loads are handled by resolving file paths and loading modules at base addresses; unloads find modules by file path, unload sections, remove them from target images, and emit unload notifications.

## Dependencies
The file uses LLDB module, module spec, plugin manager, section, object file, process, target, thread, thread-plan, logging, and breakpoint APIs. It depends on the local `DynamicLoaderHexagonDYLD.h`, which brings in the rendezvous parser.

## Integration points
The plugin integrates with plugin registration, target breakpoint creation, target image management, section load-list updates, `ThreadPlanRunToAddress` stepping, process ABI-independent TLS metadata, and runtime-linker rendezvous state.

## Risks
Several paths use `assert` for required executable, object file, symtab, and section-list state; malformed targets can fail hard in assertion-enabled builds. `ComputeLoadOffset` is hardcoded to return zero because `qOffsets` is not supported here, which can be wrong for relocated processes. The plugin deliberately maps sections with file address plus base address and does not skip zero-address sections because Hexagon uses address-zero mappings.

## Test/build signals
Runtime signals include successful registration, breakpoint placement at `_rtld_debug_state`, log messages for module load/unload paths, target image list updates, valid trampoline run-to-address plans, and TLS lookup logs showing module, link map, thread pointer, module ID, and TLS block.
