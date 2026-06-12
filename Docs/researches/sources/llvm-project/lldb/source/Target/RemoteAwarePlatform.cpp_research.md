# Research: sources/llvm-project/lldb/source/Target/RemoteAwarePlatform.cpp

## Purpose
`RemoteAwarePlatform.cpp` implements a `Platform` subclass/mixin that delegates filesystem, process, shell, OS, and launch operations to an attached remote platform when one exists, while falling back to local `Platform` behavior otherwise. It centralizes host-vs-remote dispatch for platform services.

## Important APIs and Data Structures
- `m_remote_platform_sp` is the deciding pointer for delegation.
- `GetModuleSpec` delegates only to the remote platform and otherwise returns false.
- `ResolveExecutable` handles host path normalization, remote cached executable retrieval, and base platform resolution.
- `RunShellCommand` overloads delegate command execution.
- File APIs include `MakeDirectory`, permissions, `OpenFile`, `CloseFile`, `ReadFile`, `WriteFile`, `GetFileSize`, symlink, existence, unlink, and MD5 calculation.
- Remote environment/OS APIs include working directory, file-with-UUID retrieval, OS version/build/kernel, architecture, hostname, user resolver, and environment.
- Process APIs include connection status, process info, process search, `ConnectProcess`, `LaunchProcess`, `KillProcess`, and `ConnectToWaitingProcesses`.

## Control Flow
Most methods follow a direct pattern: if `m_remote_platform_sp` is set, call the same method on it; otherwise call the base `Platform` implementation. `ResolveExecutable` has additional host/remote branching: host mode resolves native paths and executable locations aggressively, while remote mode uses `GetCachedExecutable`; both eventually use `Platform::ResolveExecutable` for final module creation. Remote working-directory and file-with-UUID methods additionally check `IsRemote()` before remote delegation where local fallback semantics differ.

## Dependencies
- `Platform` provides local fallback behavior.
- `Module`, `ModuleSpec`, `ModuleList`, `FileSpec`, `FileSystem`, `Host`, and `HostInfo` support executable and filesystem handling.
- `Debugger`, `Target`, `ProcessLaunchInfo`, and process info/match/list types support process operations.
- `Environment`, `UserIDResolver`, `Status`, timeout, and MD5 utilities support platform service APIs.

## Integration Points
- Target platform selection can wrap or reference a remote platform without forcing every caller to branch on remote state.
- Remote debugging workflows use this class for file transfer/cache, shell commands, process launch/attach, and OS metadata.
- Host debugging workflows retain base `Platform` behavior through fallback paths.

## Risks
- Delegation is shallow and assumes the remote platform has equivalent semantics; mismatches in path style, permissions, or file handles can leak through.
- `GetModuleSpec` has no local fallback, unlike many other methods.
- Some methods gate on `m_remote_platform_sp`, others on `IsRemote() && m_remote_platform_sp`; inconsistent use may matter for hybrid platform states.
- `ResolveExecutable` behavior differs significantly between host and remote, so cache invalidation and stale local copies are integration risks.

## Test/Build Signals
- Tests should cover each delegation/fallback path with and without `m_remote_platform_sp`.
- Remote integration tests should verify cached executable resolution, remote working directory persistence, shell command output/error separation, and file API round trips.
- Host tests should verify native path normalization and executable-location resolution before module creation.
