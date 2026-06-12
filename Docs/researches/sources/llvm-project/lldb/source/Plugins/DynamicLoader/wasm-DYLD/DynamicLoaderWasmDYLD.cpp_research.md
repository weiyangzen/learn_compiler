# Research: sources/llvm-project/lldb/source/Plugins/DynamicLoader/wasm-DYLD/DynamicLoaderWasmDYLD.cpp

## Purpose
`DynamicLoaderWasmDYLD.cpp` implements LLDB's WebAssembly dynamic-loader plugin. It selects wasm32 targets, asks the process for loaded modules on attach, and can load a module from target memory if normal file-based loading fails.

## Important APIs and Data Structures
Important functions are `CreateInstance()`, `DidAttach()`, `GetStepThroughTrampolinePlan()`, and `LoadModuleAtAddress()`. It uses `DynamicLoader::LoadModuleAtAddress()`, `Process::LoadModules()`, `Process::ReadModuleFromMemory()`, target image lists, and section load updates.

## Control flow
Creation checks forced mode or `llvm::Triple::wasm32`. Attach logs and delegates module enumeration to `Process::LoadModules()`. Loading first attempts the base dynamic-loader path; if that returns null, it reads the module bytes from process memory at `base_addr`, updates sections with a non-offset base address, appends the module to target images, and returns it.

## Dependencies
The file depends on LLDB module/plugin/section/target/process APIs, logging, and wasm object-file support.

## Integration points
It integrates with WebAssembly process plugins that implement `LoadModules()` and `ReadModuleFromMemory()`. Loaded modules are appended to the target image list and have sections updated through the dynamic-loader override.

## Risks
Only wasm32 auto-selection is present; wasm64 would require force or additional logic. `DidLaunch()` is empty in the header, so launch behavior depends on process-side module delivery. Memory-read failures leave modules unloaded and only logged.

## Test/build signals
Signals include wasm32 plugin selection, attach-time `LoadModules()` calls, successful memory-backed module reads, section load-address updates, and no trampoline stepping plan.
