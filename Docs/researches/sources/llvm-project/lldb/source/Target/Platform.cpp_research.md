# Research: sources/llvm-project/lldb/source/Target/Platform.cpp

## Purpose

`Platform.cpp` implements LLDB's base `lldb_private::Platform` behavior and the companion `PlatformList` lookup/creation logic. It provides the common host-vs-remote dispatch layer for platform status, architecture and OS discovery, executable/module resolution, process launching and connection, file transfer, shell execution, module caching, dynamic image loading, signal metadata, and software breakpoint trap opcodes. Derived platform plugins override the remote-specific hooks; the base class supplies host behavior through `Host`, `HostInfo`, `FileSystem`, `FileCache`, `ModuleList`, and conservative "unsupported" errors for remote operations it cannot perform generically.

The file also owns global platform settings through `PlatformProperties`, including module-cache enablement and the default cache directory under `~/.lldb/module_cache`.

## Important APIs/Data Structures

- `PlatformProperties`: wraps the `platform` option-property collection generated from `TargetProperties.inc`/`TargetPropertiesEnum.inc`; exposes `GetUseModuleCache`, `SetUseModuleCache`, `GetModuleCacheDirectory`, `SetModuleCacheDirectory`, and default cache-directory wiring.
- `Platform::GetHostPlatform`, `SetHostPlatform`, `GetHostPlatformName`, and `Create`: manage the singleton host platform and instantiate named platform plugins through `PluginManager`.
- Script auto-load helpers: `GetScriptLoadStyleForModule`, `LocateExecutableScriptingResources`, `LocateExecutableScriptingResourcesForPlatform`, `LocateExecutableScriptingResourcesFromSafePaths`, and `WarnIfInvalidUnsanitizedScriptExists`.
- Module APIs: `GetSharedModule`, `GetRemoteSharedModule`, `GetCachedSharedModule`, `GetCachedExecutable`, `GetModuleSpec`, `ResolveExecutable`, `ResolveSymbolFile`, `CallLocateModuleCallbackIfSet`, `SetLocateModuleCallback`, and `GetLocateModuleCallback`.
- File and install APIs: `Install`, `PutFile`, `GetFile`, `OpenFile`, `CloseFile`, `ReadFile`, `WriteFile`, `GetFileSize`, `MakeDirectory`, `CreateSymlink`, `Unlink`, `GetFileExists`, `GetFilePermissions`, `SetFilePermissions`, `DownloadModuleSlice`, and `DownloadSymbolFile`.
- Process APIs: `LaunchProcess`, `DebugProcess`, `ConnectProcess`, `ConnectProcessSynchronous`, `DoConnectProcess`, `ConnectRemote`, `DisconnectRemote`, `GetProcessInfo`, `FindProcesses`, `GetAllProcesses`, `KillProcess`, and `ConnectToWaitingProcesses`.
- Architecture/signal/breakpoint APIs: `GetSystemArchitecture`, `GetAugmentedArchSpec`, `CreateArchList`, `IsCompatibleArchitecture`, `GetUnixSignals`, `GetRemoteUnixSignals`, `SoftwareTrapOpcodeBytes`, `GetTrapOpcodeSizeHint`, `GetSoftwareBreakpointTrapOpcode`, and `GetTrapHandlerSymbolNames`.
- Option groups: `OptionGroupPlatformRSync`, `OptionGroupPlatformSSH`, and `OptionGroupPlatformCaching` parse rsync, SSH, and local-cache command options into simple state fields.
- `RecurseCopyBaton` plus `RecurseCopy_Callback`: local helper state and callback used by `Install` to recursively copy directories to a platform destination.
- `PlatformList`: keeps created platforms, selected-platform preference, plugin creation, architecture-compatible platform selection, and platform binary setup delegation.

## Control Flow

Initialization is intentionally lazy. `GetHostPlatformSP` returns a function-local static `PlatformSP` to avoid shared-library initialization constructors. `PlatformProperties` initializes generated platform settings, then fills the module-cache directory default from the user's home directory if no explicit value exists.

Most public methods first branch on `IsHost()`. Host paths delegate to LLDB host services such as `HostInfo`, `Host`, `FileSystem`, `FileCache`, `UnixSignals`, and `llvm::sys::fs`. Remote paths either consult cached remote state, call virtual remote hooks such as `GetRemoteOSVersion`, `GetRemoteSystemArchitecture`, `GetRemoteWorkingDirectory`, and `SetRemoteWorkingDirectory`, or return an unsupported error for behavior the base class cannot implement.

Script resource lookup starts at `LocateExecutableScriptingResources`. It gives derived platforms the first chance through `LocateExecutableScriptingResourcesForPlatform`; if none are found, it uses the module filename, the target's safe auto-load paths, and the script interpreter's sanitized Python module name. It checks newer safe paths first, warns when an unsanitized script exists but cannot be loaded safely, and returns a map from script file to per-module load style.

Module resolution flows through `GetSharedModule`. Host platforms call `ModuleList::GetSharedModule` directly. Remote platforms build a resolver that optionally prepends `m_sdk_sysroot`, falls back to the original spec, and records the resolved platform file spec. `GetRemoteSharedModule` then tries process-provided module metadata, platform-supported architectures, direct object-file module specs, locate-module callbacks, local resolver lookup, and finally `ModuleCache::GetAndPut` if module caching is enabled. Locate callbacks can return module files, symbol files, or both; this code validates existence and wires returned symbol files onto loaded modules.

Executable resolution calls `Host::ResolveExecutableInBundle`, validates existence unless a UUID was supplied, tries the requested architecture/UUID first, then iterates `GetSupportedArchitectures`. Failure diagnostics distinguish unreadable files, non-object files, and files that do not contain any architecture supported by the current platform.

Install and transfer flow normalizes the destination against the platform working directory, honors absolute destination directories, and logs fixed source/destination paths. If rsync support is enabled, `Install` delegates to `PutFile`; otherwise it copies directories recursively with `RecurseCopy_Callback`, regular files with `PutFile`, and symlinks with `CreateSymlink`. `PutFile` compares remote and local MD5 hashes when possible, skips identical uploads, creates/truncates the destination through platform file APIs, and transfers in 16 KiB blocks.

Process launch flow in `LaunchProcess` handles only the host case by applying environment-driven TTY launch flags, converting shell launches, optionally shell-expanding arguments, and calling `Host::LaunchProcess`. `DebugProcess` layers debugging semantics on top: it forces debug launch, isolates the process group, lets structured-data plugin filters adjust launch info, launches, attaches to the new process, marks it kill-on-destruction rather than detach-on-destruction, and transfers any pseudo-terminal descriptor to the `Process`.

Connection flow in `DoConnectProcess` creates a target when none was supplied, creates a process plugin instance, optionally hijacks events for synchronous mode, calls `Process::ConnectRemote`, waits for the initial stop in synchronous mode, restores events, and reports the stop through `Process::HandleProcessStateChangedEvent`.

Breakpoint trap selection maps `llvm::Triple` machine types to static opcode bytes. ARM and RISC-V use size hints to select shorter encodings for Thumb/compressed instructions. `GetSoftwareBreakpointTrapOpcode` obtains the target architecture, infers a two-byte hint from alternate ISA address class or RISC-V compressed flags, and installs the opcode into the breakpoint site.

`PlatformList` lookup first searches already-created platforms by name or compatible architecture, then asks platform plugin creation callbacks for exact and compatible matches. For multiple candidate architectures, it prefers the selected platform, then the host platform, then a single platform that supports all requested architectures.

## Dependencies

- LLDB core model: `Debugger`, `Target`, `Process`, `Module`, `ModuleSpec`, `ModuleList`, `ObjectFile`, `BreakpointSite`, `BreakpointLocation`, `Stream`, `Status`, `Args`, `Environment`, `UnixSignals`, and `ModuleCache`.
- LLDB host/services: `Host`, `HostInfo`, `FileSystem`, `FileCache`, `OptionParser`, and user/group resolution.
- LLDB plugin and interpreter infrastructure: `PluginManager`, structured-data plugin callbacks, `ScriptInterpreter`, target auto-load settings, and platform plugin create callbacks.
- LLVM support libraries: `llvm::Triple`, `ArchSpec` integration, `VersionTuple`, `SmallDenseMap`, `ArrayRef`, `SmallString`, `ListSeparator`, `formatv`, `raw_fd_ostream`, `llvm::sys::fs`, and MD5 utilities.
- Generated property metadata from `TargetProperties.inc` and `TargetPropertiesEnum.inc`.
- POSIX-ish constants and process behavior: signal `SIGKILL`, mmap flag values, shell and process launch semantics, and filesystem permissions.

## Integration Points

- Platform plugins register creation callbacks with `PluginManager`; `Platform::Create` and `PlatformList` use those callbacks for named and architecture-based platform selection.
- Native platform initialization calls `Platform::SetHostPlatform`, making the host platform globally available to targets and platform lists.
- Targets use this class for executable resolution, architecture compatibility, safe auto-loading of scripting resources, selected platform status, and shell/process operations.
- Processes contribute remote module specs and system architecture data to module lookup and are created/connected through target process plugin factories.
- The module cache integrates remote file downloads with `ModuleCache::GetAndPut`, `DownloadModuleSlice`, and optional `DownloadSymbolFile` overrides.
- `m_locate_module_callback` lets external systems inject custom module/symbol lookup, such as build artifact caches or symbol servers, before the default remote download/cache path.
- Structured-data plugins can filter `ProcessLaunchInfo` before `DebugProcess` launches a debugee.
- Command option parsing for platform rsync, SSH, and caching is implemented through `OptionGroupPlatformRSync`, `OptionGroupPlatformSSH`, and `OptionGroupPlatformCaching`.
- Breakpoint machinery calls `GetSoftwareBreakpointTrapOpcode` to install platform/architecture-specific trap instructions.

## Risks

- Host-vs-remote defaults are broad and asymmetric: many remote methods return unsupported or placeholder values unless derived platforms override them, so new platform plugins must audit inherited behavior carefully.
- Cached OS version and system architecture state depends on whether values were manually set before connection. Incorrect `m_*_set_while_connected` handling can leave stale remote metadata after connecting.
- `Install` has subtle destination normalization rules around relative paths, empty filenames, working directories, symlinks, and directory recursion. Regressions can copy into the wrong path or fail remote installs.
- `PutFile` assumes platform file APIs behave consistently for offset writes and close semantics; partial writes seek the source stream forward to match the remote offset, which is sensitive to unusual write failures.
- MD5 comparison is best-effort. If either local or remote hashing fails, uploads proceed; if a remote platform reports an incorrect MD5, files can be skipped incorrectly.
- `GetRemoteSharedModule` has several fallback layers. Bugs in callback validation, UUID handling, platform file spec restoration, sysroot prepending, or cache hostname selection can lead to wrong modules or mismatched symbols.
- Locate-module callbacks clear UUIDs before loading callback-provided module files because UUIDs may hold MD5 content hashes. This is intentional but easy to misuse if callers expect strict UUID validation after callbacks.
- Script auto-load lookup only supports Python in this base path and intentionally stops after finding the first matching safe directory. Path ordering and sanitized-name warnings are security-sensitive.
- `SoftwareTrapOpcodeBytes` is a central table of target instruction encodings. Adding architectures or compressed instruction modes requires exact byte order and size-hint behavior, or software breakpoints can corrupt inferior code.
- `PlatformList::GetOrCreate` can return `nullptr` when multiple platforms match an architecture set with no clear disambiguation; callers must handle ambiguity.

## Test/Build Signals

- Build coverage should compile LLDB target code that includes `TargetProperties.inc`/`TargetPropertiesEnum.inc` and links against host, plugin, module-cache, and LLVM support components used here.
- Unit or API tests should cover host `ResolveExecutable` diagnostics for missing, unreadable, non-object, wrong-architecture, and multi-architecture executable files.
- Remote-platform tests should exercise `GetSharedModule`/`GetRemoteSharedModule` with process-provided module specs, sysroot fallback, locate-module callbacks returning module-only, symbol-only, both, nonexistent files, and module-cache hits/misses.
- File-transfer tests should cover `Install` for regular files, directories, symlinks, relative destinations, empty destinations, missing working directories, MD5 skip behavior, and partial-write paths where feasible.
- Process tests should cover host `LaunchProcess`, shell launch conversion, shell argument expansion failures, `DebugProcess` launch-and-attach behavior, and synchronous `ConnectProcess` event handling.
- Script auto-load tests should verify safe-path reverse ordering, Python-only behavior, sanitized module names, keyword/reserved-character warnings, and per-module load-style selection.
- Architecture tests should verify `GetAugmentedArchSpec`, `IsCompatibleArchitecture`, and `PlatformList` selection for exact match, compatible match, selected-platform preference, host preference, and ambiguous architecture lists.
- Breakpoint tests should assert trap opcode bytes and size selection for x86, ARM/Thumb, RISC-V compressed/non-compressed, and other supported triples when those targets are enabled.
