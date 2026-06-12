# Research: sources/llvm-project/lldb/source/Host/posix/HostInfoPosix.cpp

## Purpose
Implements POSIX host information queries for LLDB, including OS version/build strings, hostname, page size, user/group IDs, default shell, SDK root, environment variables, and plugin/support directories.

## Important APIs/Data Structures
Important methods include `GetOSVersion`, `GetPageSize`, `GetHostname`, `GetOSKernelDescription`, `GetOSBuildString`, `GetSDKRoot`, `GetUserIDResolver`, user/group ID accessors, `GetDefaultShell`, `ComputeSupportExeDirectory`, `ComputeSystemPluginsDirectory`, `ComputeUserPluginsDirectory`, `ComputeHeaderDirectory`, and `GetEnvironmentVar`. `PosixUserIDResolver` and `PasswdEntry` provide username/group-name lookup.

## Control Flow
`GetOSVersion` lazily caches the numeric prefix of `uname().release` using `llvm::call_once`. User and shell lookups use `getpwuid_r` and group lookup uses `getgrgid_r` with a fallback to `getgrgid` where supported. Directory computations prefer install-relative locations where possible, then fall back to program or conventional POSIX paths. User plugin location follows `XDG_DATA_HOME` or `~/.local/share/lldb`.

## Dependencies
Uses LLDB `HostInfo`, `FileSystem`, `FileSpec`, `UserIDResolver`, LLVM path/string helpers, `ManagedStatic`, and POSIX `uname`, `gethostname`, `getpwuid_r`, `getgrgid_r`, UID/GID calls, and `getenv`.

## Integration Points
Provides host metadata to LLDB initialization, platform selection, plugin loading, support executable discovery, shell launch defaults, diagnostics, and user/group display.

## Risks
Kernel release parsing intentionally ignores suffixes, which is useful for Linux but can discard host-specific data. Directory defaults are convention-based and may not match relocatable or packaged installs. Group lookup is partially disabled for old Android API levels. Environment-derived paths depend on process environment consistency.

## Test/Build Signals
HostInfo tests should verify OS version parsing, default shell precedence, XDG plugin paths, support executable discovery, and user/group resolver fallbacks. Build signals include platform headers for passwd/group APIs and compile-time install directory macros.
