# Research: sources/llvm-project/lldb/source/Plugins/Platform/AIX/PlatformAIX.cpp

## Purpose
This implementation defines LLDB's AIX platform plugin. It supports host registration on AIX, remote AIX platform creation, supported architecture reporting, basic status output, and AIX-specific `mmap` argument translation.

## Important APIs/data structures
Key APIs are `PlatformAIX::CreateInstance`, `Initialize`, `Terminate`, `GetStatus`, `GetSupportedArchitectures`, `CalculateTrapHandlerSymbolNames`, `GetTrapHandlerUnwindPlan`, `GetMmapArgumentList`, and `GetSiginfoType`. `g_initialize_count` prevents duplicate plugin registration. AIX `mmap` flag constants are represented locally as `MapVariable`, `MapPrivate`, and `MapAnonymous`; `_AIX` builds static-assert them against system header values.

## Control flow
`CreateInstance` creates a remote `PlatformAIX(false)` when forced or when the supplied architecture triple has OS `AIX`. `Initialize` initializes `PlatformPOSIX`, installs a host platform on `_AIX` hosts, and registers `remote-AIX`. `Terminate` unregisters once the reference count reaches zero and terminates POSIX platform support. Construction chooses the host default architecture in host mode and a remote `ppc64-aix` list otherwise. `GetMmapArgumentList` maps LLDB's generic private/anonymous flags onto AIX constants and returns six syscall arguments.

## Dependencies
The file depends on `PlatformAIX.h`, `PlatformPOSIX`, `PluginManager`, `HostInfo`, `Stream`, `Status`, `Log`, `UnwindPlan`, and POSIX `uname` when `LLDB_ENABLE_POSIX` is true. It includes ARM64 register utilities, although this implementation currently returns no trap unwind plan.

## Integration points
The plugin is registered with `PluginManager` under `remote-AIX`. Host mode integrates with `Platform::SetHostPlatform` on AIX builds. Remote architecture queries can delegate to `m_remote_platform_sp`. `GetMmapArgumentList` integrates with expression/materialization paths that need remote memory allocation.

## Risks
The supported remote architecture list is currently limited to `ppc64`, which may exclude future AIX architectures. Trap handler and siginfo support are placeholders, so signal unwinding and rich signal metadata may be unavailable. `GetStatus` only reports kernel details in host mode and only with POSIX enabled.

## Test/build signals
Builds should verify `_AIX` and non-AIX hosts compile. Runtime checks should cover plugin auto-selection from an AIX triple, forced platform creation, host status on AIX, and `mmap` flag translation for private and anonymous mappings.
