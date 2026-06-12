# Research: sources/llvm-project/lldb/source/Plugins/DynamicLoader/POSIX-DYLD/DynamicLoaderPOSIXDYLD.cpp

## Purpose
`DynamicLoaderPOSIXDYLD.cpp` implements LLDB's dynamic loader plugin for Linux and BSD-style POSIX ELF processes. It rebases the main executable, discovers vDSO/interpreter modules, installs rendezvous breakpoints, loads modules from the runtime linker link map, handles unloads, provides trampoline stepping, resolves ELF TLS addresses, and contributes dynamic memory ranges for core saving.

## Important APIs and Data Structures
Key plugin APIs are `CreateInstance()`, `DidAttach()`, `DidLaunch()`, `SetRendezvousBreakpoint()`, `RefreshModules()`, `LoadAllCurrentModules()`, `LoadVDSO()`, `LoadInterpreterModule()`, `LoadModuleAtAddress()`, `ComputeLoadOffset()`, `GetThreadLocalData()`, and `CalculateDynamicSaveCoreRanges()`. Data members include `m_rendezvous`, `m_auxv`, `m_dyld_bid`, `m_vdso_base`, `m_interpreter_base`, `m_interpreter_module`, `m_initial_modules_added`, and a mutex-protected map from module weak pointers to link-map addresses.

## Control flow
On attach or launch, the plugin reads auxv, resolves the executable, computes load offset, updates executable sections, then either sets a rendezvous breakpoint immediately or probes the process entry point. Entry breakpoint hits load all current modules and set the rendezvous breakpoint. Rendezvous breakpoint hits call `RefreshModules()`, which resolves the link map, loads newly reported modules, unloads missing ones, and notifies the target. Module loads can run through the debugger thread pool. TLS lookup reads module ID from the link map, finds the thread's DTV from thread metadata and architecture-specific layouts, then computes the variable address.

## Dependencies
This file depends on `DYLDRendezvous`, `AuxVector`, ELF object support, placeholder object files for core files, process memory/module APIs, target module lists, breakpoints, thread plans, register contexts, and LLVM ELF/triple/thread-pool utilities.

## Integration points
It registers as the `posix-dyld` plugin for FreeBSD, Linux, NetBSD, and OpenBSD targets. It drives `Target::ModulesDidLoad/Unload`, `Process::LoadModules`, `Process::ReadModuleFromMemory`, module prefetching, section load/unload common routines, and core-save range calculation.

## Risks
Sensitive areas include breakpoints resolving to exactly one location, races in parallel module loading, stale weak interpreter module state, core-file placeholder module accuracy, Android process-name workarounds, PPC64 entry descriptors, TLS layout differences across architectures, and missing/incorrect auxv values.

## Test/build signals
Build signals come from the POSIX-DYLD plugin and ELF dependencies. Runtime signals include attach/launch tests, `dlopen`/`dlclose` notifications, vDSO visibility, interpreter breakpoints on Arm/Thumb, core-file module recovery, trampoline stepping, and TLS expression tests on x86, ARM/AArch64, and RISC-V.
