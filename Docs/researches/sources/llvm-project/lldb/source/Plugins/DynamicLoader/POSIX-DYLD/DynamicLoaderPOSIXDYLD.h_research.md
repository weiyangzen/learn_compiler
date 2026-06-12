# Research: sources/llvm-project/lldb/source/Plugins/DynamicLoader/POSIX-DYLD/DynamicLoaderPOSIXDYLD.h

## Purpose
`DynamicLoaderPOSIXDYLD.h` declares the POSIX ELF dynamic-loader plugin class. It defines how LLDB's `DynamicLoader` interface is specialized for runtime linker rendezvous events, section rebasing, TLS lookup, interpreter/vDSO handling, and core-save range discovery.

## Important APIs and Data Structures
Public APIs include plugin registration, `CreateInstance()`, `DidAttach()`, `DidLaunch()`, `GetStepThroughTrampolinePlan()`, `CanLoadImage()`, `GetThreadLocalData()`, `LoadModuleAtAddress()`, and `CalculateDynamicSaveCoreRanges()`. Protected helpers cover rendezvous breakpoints, entry probing, module refresh, executable resolution, auxv handling, and unwind policy. The class stores rendezvous state, auxv, base addresses, breakpoint ID, interpreter weak pointer, initial-module flag, and a synchronized module-to-link-map cache.

## Control flow
The header shows a two-stage startup model: attach/launch establish executable load addresses, then rendezvous or entry callbacks finish loading dependent modules. Subsequent dynamic loader callbacks refresh module state. TLS lookup relies on the module cache populated during section updates.

## Dependencies
The declaration depends on `DYLDRendezvous`, `AuxVector`, `DynamicLoader`, `ModuleList`, stoppoint callback context, mutex-protected maps, and LLDB address/module/thread abstractions.

## Integration points
The class is instantiated by the plugin manager for POSIX triples. It integrates with `Target` module notifications, `Process` auxv and memory APIs, `DynamicLoader` common section helpers, and `DYLDRendezvous` state.

## Risks
The synchronized map is necessary because module loading may happen in parallel; bypassing accessor methods would be unsafe. Weak interpreter storage avoids ownership cycles but requires careful locking during refresh. Header-level override contracts must stay aligned with `DynamicLoader` base-class expectations.

## Test/build signals
Signals include successful compilation of POSIX-DYLD and tests that exercise plugin selection, module load/unload callbacks, TLS resolution, `LoadModuleAtAddress()` fallback behavior, and core-save range additions.
