# Research: sources/llvm-project/lldb/source/Plugins/DynamicLoader/Windows-DYLD/DynamicLoaderWindowsDYLD.cpp

## Purpose
`DynamicLoaderWindowsDYLD.cpp` implements LLDB's Windows dynamic-loader plugin. It tracks DLL load/unload events reported by the process, rebases executable sections on attach/launch, requests module loading from the process, and supplies a small x86 trampoline stepping plan.

## Important APIs and Data Structures
Key APIs are `CreateInstance()`, `OnLoadModule()`, `OnUnloadModule()`, `GetLoadAddress()`, `DidAttach()`, `DidLaunch()`, `CanLoadImage()`, and `GetStepThroughTrampolinePlan()`. The file uses `m_loaded_modules`, mapping base addresses to weak module pointers, plus `ModuleSpec`, `ModuleList`, and `UpdateLoadedSectionsCommon()`/`UnloadSectionsCommon()`.

## Control flow
Plugin creation selects Win32 triples or forced mode. Attach and launch get the target executable, resolve its load address from cache or `Process::GetFileLoadAddress()`, update loaded sections, notify the target, and ask the process to load modules. `OnLoadModule()` resolves or reuses a module, inserts it into the map, updates sections, and emits `ModulesDidLoad()`. `OnUnloadModule()` removes one base address, checks whether the same module remains loaded elsewhere, and either updates remaining sections or fully unloads and notifies.

## Dependencies
The implementation depends on LLDB module/target/process APIs, platform file specs, register contexts, instruction disassembly, thread instruction-stepping plans, logging, and LLVM triples.

## Integration points
Process plugins call `OnLoadModule()` and `OnUnloadModule()` as Windows loader events arrive. Target module notifications update breakpoints and symbol state. `Process::LoadModules()` provides initial or refreshed module enumeration.

## Risks
The cache can contain multiple base addresses for one module, so unload handling must avoid fully unloading still-mapped DLLs. Weak pointers avoid locking DLL files on disk but can expire. x86 trampoline detection is mnemonic-specific (`jmpl`, `nop`) and may not cover all compiler/linker patterns.

## Test/build signals
Signals include Windows plugin selection, executable rebase after ASLR, DLL load/unload notifications, repeated module mappings, absence of file locking after unload, and x86 import-address-table trampoline stepping behavior.
