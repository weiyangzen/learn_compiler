# Research: sources/llvm-project/lldb/include/lldb/Host/linux/HostInfoLinux.h

## Purpose
Declares the Linux-specific HostInfo specialization used to answer LLDB host queries on Linux while sharing the common HostInfoPosix contract.

## Important APIs and Data Structures
`HostInfoLinux` derives from `HostInfoPosix` and exposes static host hooks such as initialization/termination when needed, `GetProgramFileSpec`, OS version or build-string queries, shell selection, architecture support, SDK/toolchain discovery, or temp-directory computation depending on the platform.

## Control Flow
The flow is static-dispatch oriented: `HostInfoBase` selects this platform class at build time, callers ask for host facts through the generic HostInfo facade, and the platform implementation fills `FileSpec`, `VersionTuple`, architecture, or string results. No per-instance state is declared in this header.

## Dependencies
Includes POSIX host support plus `StringRef` and `VersionTuple`; Linux adds distribution id, lifecycle hooks, program file discovery, and host architecture support.

## Integration Points
The header integrates LLDB's cross-platform host facade with platform implementation files and consumers in command startup, process launch, module discovery, support executable lookup, and platform plugins.

## Risks
The main risk is returning host paths or architecture data with subtly different semantics across platforms. Startup and launch code often assumes these values are canonical, so changes can affect default shell lookup, support binary discovery, SDK selection, or executable path reporting.

## Test/Build Signals
Build coverage is platform-gated by LLDB's Host library configuration. Useful signals are a successful LLDB build for the named platform, host unit tests around process/file/socket helpers, and gdb-remote/native-process integration tests that exercise the concrete implementation behind this header.
