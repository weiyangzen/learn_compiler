# Research: sources/llvm-project/lldb/source/Plugins/DynamicLoader/wasm-DYLD/DynamicLoaderWasmDYLD.h

## Purpose
`DynamicLoaderWasmDYLD.h` declares LLDB's WebAssembly dynamic-loader plugin in the `lldb_private::wasm` namespace. It provides the dynamic-loader override surface needed for wasm module discovery and memory-backed module loading.

## Important APIs and Data Structures
The class declares plugin lifecycle methods, `CreateInstance()`, `DidAttach()`, empty `DidLaunch()`, `CanLoadImage()`, `GetStepThroughTrampolinePlan()`, `LoadModuleAtAddress()`, and `GetPluginName()`. It has no additional persistent data members beyond the `DynamicLoader` base.

## Control flow
The header shows a deliberately small loader: attach performs work, launch is a no-op, image loading is allowed, trampoline stepping is unsupported, and module loading is customized by overriding `LoadModuleAtAddress()`.

## Dependencies
The declaration depends on LLDB's `DynamicLoader` base class and forward types for threads, modules, file specs, and addresses.

## Integration points
The plugin manager uses the static name `wasm-dyld`. WebAssembly process implementations provide module enumeration and memory reads consumed by the implementation.

## Risks
The lack of internal state keeps the plugin simple but means it relies heavily on the process plugin for accurate module lifecycle information. Empty launch handling may be insufficient for engines that need launch-time module discovery.

## Test/build signals
Signals include successful plugin registration, wasm target selection, attach-time module loading, memory-backed fallback loading, and expected null trampoline plans.
