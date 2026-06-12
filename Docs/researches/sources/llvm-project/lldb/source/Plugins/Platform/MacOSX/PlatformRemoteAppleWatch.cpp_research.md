# Research: sources/llvm-project/lldb/source/Plugins/Platform/MacOSX/PlatformRemoteAppleWatch.cpp

## Purpose
Implements the remote watchOS platform plugin.

## Important APIs/data structures
Defines registration for `remote-watchos`, triple-based factory selection, architecture lists for watchOS device cores, and watchOS device-support/platform names.

## Control flow
`CreateInstance` accepts forced creation or ARM/AArch64/AArch64_32/thumb Apple triples with OS `WatchOS`. On Apple ARM hosts, non-forced creation is disabled to avoid treating a local watch environment as remote. Architecture enumeration varies by current system core and includes armv7k, arm64_32, armv7/s, and thumb variants.

## Dependencies
Depends on `PlatformRemoteDarwinDevice`, Darwin base lifecycle, `ArchSpec`, LLVM triples, plugin manager, and LLDB logging.

## Integration points
Registered as `remote-watchos` and initialized by `PlatformMacOSX.cpp` on Apple builds. Inherited SDK lookup uses `watchOS DeviceSupport` and `WatchOS.platform`.

## Risks
Host-platform conditional behavior is subtle: local watch-like Apple ARM execution should not auto-create this remote plugin. Architecture lists contain older watch families that may age independently of toolchain support.

## Test/build signals
Validate watchOS triple matching, local Apple ARM non-forced rejection, forced selection, and supported architecture sets for representative system cores.
