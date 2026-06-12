# Research: sources/llvm-project/lldb/include/lldb/Core/PluginInterface.h

## Purpose
`PluginInterface.h` defines the minimal base class for LLDB plugin objects. It requires each plugin instance to expose its plugin name.

## Important APIs/Data Structures
`PluginInterface` has a virtual destructor, pure virtual `llvm::StringRef GetPluginName()`, default construction, and deleted copy/assignment.

## Control Flow
Concrete plugin classes derive from this interface and implement `GetPluginName`. Plugin discovery and factory APIs can then return objects through category-specific base classes that also satisfy `PluginInterface`.

## Dependencies
The only direct dependency is LLVM `StringRef`.

## Integration Points
`Disassembler`, `EmulateInstruction`, `Highlighter`, `ProtocolServer`, and many other plugin-backed classes use this common contract. `PluginManager` operates on plugin names and registration callbacks.

## Risks
The returned `StringRef` must refer to storage that outlives the call. Copying is intentionally disabled, so plugin instances should be moved or owned through pointers where applicable.

## Test/Build Signals
Build failures surface when derived plugin interfaces do not implement `GetPluginName`. Tests can use trivial plugin subclasses to validate registration and name lookup behavior elsewhere.
