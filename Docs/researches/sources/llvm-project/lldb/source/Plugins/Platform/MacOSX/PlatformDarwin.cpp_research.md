# Research: sources/llvm-project/lldb/source/Plugins/Platform/MacOSX/PlatformDarwin.cpp

## Purpose
This file implements shared Darwin platform behavior for LLDB. It covers plugin settings, dSYM scripting resource discovery, symbol trust checks, shared module lookup, shared cache loading, breakpoint opcodes, architecture compatibility, launch/debug behavior, SDK discovery, crash information extraction, Clang module compilation options, executable lookup, and safe auto-load paths.

## Important APIs/data structures
Major APIs include `Initialize`, `Terminate`, `DebuggerInitialize`, `GetExtraStartupCommands`, `PutFile`, `LocateExecutableScriptingResourcesFromDSYM`, `LocateExecutableScriptingResourcesForPlatform`, `IsSymbolFileTrusted`, `ResolveSymbolFile`, `GetSharedModule`, `GetModuleFromSharedCaches`, `GetSoftwareBreakpointTrapOpcode`, `SetThreadCreationBreakpoint`, architecture helpers, `GetResumeCountForLaunchInfo`, `DebugProcess`, `CalculateTrapHandlerSymbolNames`, SDK directory functions, `ParseVersionBuildDir`, crash extraction APIs, `AddClangModuleCompilationOptionsForSDKType`, `GetFullNameForDylib`, `GetOSVersion`, `LocateExecutable`, `LaunchProcess`, `FindBundleBinaryInExecSearchPaths`, SDK debug-info APIs, and `GetSafeAutoLoadPaths`. `PlatformDarwinProperties` manages the `ignored-exceptions` setting and validates exception masks.

## Control flow
Initialization registers the abstract `darwin` plugin and settings; `CreateInstance` returns null because concrete subclasses are expected. Startup commands encode ignored exceptions as `QSetIgnoredExceptions:<mask>`. File upload unlinks first to avoid invalid cached code signatures. Shared module resolution tries remote platform resolution, local shared modules, executable search paths, bundles, and shared caches. Breakpoint opcodes are selected by architecture with Thumb auto-detection. Launch adds `OS_ACTIVITY_DT_MODE` unless disabled. Crash extraction reads `__crash_info` sections and process metadata, caching results in the process dictionary. SDK resolution merges compile-unit SDK info, falls back through `HostInfo::GetSDKRoot`, and contributes `-isysroot` plus minimum-version flags for Clang modules.

## Dependencies
The file depends on many LLDB subsystems: breakpoints, modules, symbol files, object files, dynamic loaders, targets, processes, host/Xcode information, XML/property support, command options, structured data, logging, and Clang option tables. Apple-specific symbol trust uses `HostInfoMacOSX` under `__APPLE__`.

## Integration points
Concrete Darwin platforms and simulator/device classes inherit this behavior. It integrates with the plugin manager, target module search paths, global shared cache image lookup, debugserver startup packets, dSYM Python auto-loading, Darwin dynamic loader shared cache metadata, and Xcode SDK discovery.

## Risks
The file encodes many Darwin ABI and tooling assumptions: dSYM layout, trusted code-signing behavior, shared cache metadata, breakpoint opcodes, shell re-exec behavior, SDK directory layout, and crash annotation structure version. SDK resolution can be expensive and environment-sensitive. `CreateInstance` being intentionally null means concrete subclasses must register separately.

## Test/build signals
Tests should cover exception mask validation, startup command generation, dSYM Python script lookup and trust behavior, shared cache module lookup, bundle search paths, breakpoint opcodes for ARM/Thumb/AArch64/PPC, launch environment injection, SDK version/build parsing, crash info extraction, and generated Clang module options. Build signals include generated MacOSX property includes and Clang option table availability.
