# Research: sources/llvm-project/lldb/include/lldb/Target/JITLoader.h

## Purpose
`JITLoader.h` defines LLDB's plugin interface for tracking code generated at runtime. JIT loaders resemble dynamic loaders but can have multiple instances per process and do not rely on the target's system dynamic loader.

## Important APIs/Data Structures
`JITLoader` derives from `PluginInterface` and stores `Process *m_process`. `LoadPlugins(Process *, JITLoaderList &)` discovers applicable plugins. Concrete plugins implement `DidAttach`, `DidLaunch`, and `ModulesDidLoad`.

## Control Flow
During process setup, `LoadPlugins` populates a `JITLoaderList`. After attach or launch, the process/list calls the corresponding lifecycle method on each loader. When modules load, `ModulesDidLoad` lets plugins probe for JIT registration hooks or metadata entry points.

## Dependencies
The header depends on `<vector>`, `PluginInterface`, and `JITLoaderList`. It relies on forward declarations for `Process` and `ModuleList`.

## Integration Points
JIT loaders integrate with `Process`, `JITLoaderList`, module-load notifications, runtime code registration, and symbol/module creation for generated code.

## Risks
Multiple JIT loaders may operate in the same process, so implementations must avoid duplicate registration or conflicting breakpoints. The raw process pointer assumes plugin lifetime is process-bound. The comment says it scans dynamic loader plugins, but the class is specifically for JIT loader plugins; consumers should follow the API name.

## Test/Build Signals
Concrete plugin tests should cover plugin discovery, attach/launch lifecycle calls, module-load probing, and coexistence of multiple JIT loader plugins. Build failures surface if pure virtual lifecycle methods are not implemented.
