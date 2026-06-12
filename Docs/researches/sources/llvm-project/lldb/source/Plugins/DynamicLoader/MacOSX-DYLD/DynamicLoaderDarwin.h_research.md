# Research: sources/llvm-project/lldb/source/Plugins/DynamicLoader/MacOSX-DYLD/DynamicLoaderDarwin.h

## Purpose
This header declares the common base class for Darwin user-process dynamic-loader plugins. It centralizes image metadata, module lookup/loading, section load/unload mapping, DYLD module tracking, trampoline stepping, equivalent-symbol lookup, TLS lookup, and dyld-SPI selection shared by the modern and legacy macOS DYLD loaders.

## Important APIs/data structures
`DynamicLoaderDarwin` derives from `lldb_private::DynamicLoader`. It implements attach/launch handling, trampoline stepping, `FindEquivalentSymbols`, `GetThreadLocalData`, `AlwaysRelyOnEHUnwindInfo`, and `GetStartAddress`, while leaving image-fetch and notification-breakpoint details abstract.

`Segment` stores Mach-O segment metadata: name, vmaddr, vmsize, file offset/size, protections, section count, and flags. `ImageInfo` stores one loaded image's mach header address, slide, file path, UUID, Mach-O header, segments, load stop ID, OS/platform metadata, and SDK version.

Key state includes weak references to dyld and libpthread modules, cached `pthread_getspecific` address, per-thread pthread TLS cache, current dyld image infos, dyld image stop ID, the current dyld `ImageInfo`, and a recursive mutex.

## Control flow
`DidAttach` and `DidLaunch` initialize state, perform the concrete initial image fetch, and install the concrete notification breakpoint. Shared add/unload helpers find modules, load them from disk, shared cache, or memory, update section load addresses from Mach-O segments and slides, and notify the target of module changes.

Process state changes clear state on disconnect/exit and retry image fetch/breakpoint setup on stops until notification is installed. TLS lookup reads a three-pointer TLS descriptor and either calls a TLS thunk or calls `pthread_getspecific`.

## Dependencies
The header depends on LLDB Mach-O, dynamic-loader, process, file, structured-data, UUID, and target-parser triple APIs. It uses standard maps, vectors, and recursive mutexes.

## Integration points
Concrete subclasses `DynamicLoaderMacOS` and `DynamicLoaderMacOSXDYLD` provide image discovery and notification mechanics. The base integrates with target module lists, shared cache image lookup, process memory module loading, target section load lists, Objective-C runtime unwind policy, expression/function-call machinery for TLS, and debugger process-state data.

## Risks
The common module mapping logic relies on accurate Mach-O segment metadata and slide calculation. Shared-cache fallback only applies when host and target architectures are compatible. TLS lookup may run code in the inferior, so process state and ABI support matter. The base uses stop IDs to suppress duplicate work, making stale stop tracking a possible source of missed updates.

## Test/build signals
Build signals are successful compilation with both Darwin subclasses. Runtime signals include correct initial `ModulesDidLoad`, stable dyld module tracking, correct `__PAGEZERO` invalid-region registration, trampoline step-through plans for reexports/resolvers/branch islands, valid TLS lookup for Darwin TLS variables, and correct choice from `UseDYLDSPI`.
