# Research: sources/llvm-project/lldb/source/Host/common/HostInfoBase.cpp

## Purpose
`HostInfoBase.cpp` implements cached host identity and LLDB installation path discovery shared by platform-specific `HostInfo` subclasses. It also manages LLDB temp directories, home/plugin directories, architecture defaults, and lifecycle of the system log channel.

## Important APIs and Data Structures
`HostInfoBaseFields` stores all cached values and `llvm::once_flag` guards. Public APIs include `Initialize`, `Terminate`, `GetTargetTriple`, `GetArchitecture`, `ParseArchitectureKind`, path getters such as `GetShlibDir`, `GetSupportExeDir`, `GetUserHomeDir`, `GetUserLLDBDir`, `GetProcessTempDir`, and compute helpers such as `ComputeSharedLibraryDirectory`, `ComputeProcessTempFileDirectory`, and `ComputeHostArchitectureSupport`.

## Control Flow
`Initialize` allocates the global fields and enables system logging; `Terminate` disables logging and deletes fields. Each getter uses `llvm::call_once` to compute a value at first use, logs the result, and caches an empty `FileSpec` on failure. The `HostInfoBaseFields` destructor removes the process temp directory if it exists. Architecture support is derived from `llvm::sys::getProcessTriple`, producing 64-bit and sometimes 32-bit variants. Path computation uses the loaded LLDB library location, system temp directory, tilde resolution, and fixed `.lldb` conventions.

## Dependencies
This file depends on `HostInfo`, `Host`, `FileSystem`, `ArchSpec`, LLDB logging, and LLVM target parser, path, filesystem, and threading utilities.

## Integration Points
Interactive history, shell-command temp files, support executable discovery, plugin lookup, and architecture defaults all consume this data. Platform subclasses can override compute functions and install a shared-library directory helper before the shared library directory is first computed.

## Risks
The global `g_fields` pointer must be initialized before any getter is used. Debug builds assert if the shared-library helper is set after the directory has been computed. Process temp directory cleanup removes the whole per-process directory recursively, so path correctness matters. Several compute functions intentionally return false in the base class, leaving header/system-plugin/user-plugin directories empty unless platform code overrides them.

## Test/Build Signals
Tests should verify initialization/termination ordering, once-only caching, temp directory creation and cleanup, architecture default parsing, augmented triples, and path derivation relative to the shared library. Build signals include host triple variations and platform-specific `HostInfo` overrides.
