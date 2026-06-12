# Research: sources/llvm-project/lldb/source/API/SystemInitializerFull.cpp

## Purpose

`SystemInitializerFull.cpp` initializes and terminates the full LLDB application stack. It extends common initialization with LLVM target support, statically registered LLDB plugins, dynamic plugin loading, debugger settings, logging callbacks, and debugger startup.

## Important APIs and Data Structures

- `SystemInitializerFull::Initialize()` and `Terminate()` override `SystemInitializerCommon`.
- LLVM setup calls include `InitializeAllTargets()`, `InitializeAllAsmPrinters()`, `InitializeAllTargetMCs()`, `InitializeAllDisassemblers()`, and `llvm::cl::ParseCommandLineOptions()`.
- Plugin macros from `Plugins.def` expand into declarations, initialization, and termination calls.
- A local `LoadPlugin` lambda loads dynamic libraries and invokes the public `lldb::PluginInitialize(lldb::SBDebugger)` symbol.

## Control Flow

Initialization first runs common initialization and returns any error. It then initializes LLVM target subsystems, initializes LLVM command-line parsing once for thread-safety, initializes built-in plugins, scans dynamic plugin locations through `PluginManager`, initializes debugger settings, installs assert/error log callbacks, logs the LLDB version, and finally calls `Debugger::Initialize()` with the dynamic plugin loader. Termination reverses the major layers: debugger, settings, process trace, plugin manager, built-in plugin termination, then common termination.

## Dependencies

The file depends on `SystemInitializerCommon`, `Debugger`, `PluginManager`, `Progress`, `Host`, `CommandInterpreter`, `ProcessTrace`, LLDB version/log utilities, LLVM target selection, LLVM command-line support, MCJIT, dynamic library loading, and generated plugin definitions.

## Integration Points

`SBDebugger` uses this initializer for full LLDB operation. It is the central integration point for static plugins, dynamic user/system plugins, debugger settings, process trace support, version logging, and the LLDB assertion/error logging hooks.

## Risks

Initialization order is important: settings depend on registered plugins, and command-line parsing is deliberately forced early because it is not thread-safe. Dynamic plugin loading relies on a mangled symbol name and can fail with platform ABI changes. Termination order must remain the reverse of initialization to avoid dangling plugin/debugger state.

## Test/Build Signals

Build signals include full LLDB API linkage with all plugin declarations from `Plugins.def`. Runtime signals include `SBDebugger::Initialize()` success, all built-in plugins available, dynamic plugin load errors reported clearly, settings initialized after plugins, and clean shutdown without leaked plugin or debugger state.
