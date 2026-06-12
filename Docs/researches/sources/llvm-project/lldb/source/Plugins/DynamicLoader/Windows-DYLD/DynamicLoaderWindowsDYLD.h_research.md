# Research: sources/llvm-project/lldb/source/Plugins/DynamicLoader/Windows-DYLD/DynamicLoaderWindowsDYLD.h

## Purpose
`DynamicLoaderWindowsDYLD.h` declares LLDB's Windows dynamic-loader plugin. It exposes process-driven module load/unload hooks and dynamic-loader overrides for attach, launch, image loading, and trampoline stepping.

## Important APIs and Data Structures
The public interface includes plugin registration, `CreateInstance()`, `OnLoadModule()`, `OnUnloadModule()`, `DidAttach()`, `DidLaunch()`, `CanLoadImage()`, and `GetStepThroughTrampolinePlan()`. The protected `GetLoadAddress()` helper resolves executable bases. The main data structure is `llvm::DenseMap<addr_t, ModuleWP> m_loaded_modules`.

## Control flow
The class receives loader events externally through `OnLoadModule()`/`OnUnloadModule()` rather than setting rendezvous breakpoints. Attach/launch resolve base addresses and trigger process module enumeration. Trampoline stepping is delegated to the implementation.

## Dependencies
The header depends on `DynamicLoader`, forward LLDB module types, `ModuleSpec`, and LLVM dense maps through the included base and forward headers.

## Integration points
Windows process plugins call the load/unload hooks. Plugin manager registration uses the static name `windows-dyld`. Target/module state is updated by implementation methods.

## Risks
The comments document why weak pointers are intentional: holding strong module references can keep Windows DLL files mapped and locked. Code using this map must tolerate expired weak pointers and multiple base addresses for one module.

## Test/build signals
Signals include compilation against `DynamicLoader` overrides, plugin registration by name, Windows process event delivery, and tests confirming modules can be unloaded without keeping DLL files locked.
