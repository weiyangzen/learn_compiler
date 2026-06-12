# Research: sources/llvm-project/lldb/source/Plugins/Platform/MacOSX/PlatformRemoteAppleTV.cpp

## Purpose
Implements the remote tvOS platform plugin.

## Important APIs/data structures
Defines lifecycle registration for `remote-tvos`, `CreateInstance`, supported architecture selection based on system architecture, and tvOS device-support/platform names.

## Control flow
The factory accepts forced creation or ARM/AArch64/thumb Apple triples whose OS is `TvOS`. Supported architectures are selected from the connected system core, with arm64 systems allowing arm64, armv7s, armv7, thumbv7s, and thumbv7 variants.

## Dependencies
Depends on `PlatformRemoteDarwinDevice`, `PlatformDarwin`, `ArchSpec`, `PluginManager`, logging, and LLDB target/process declarations.

## Integration points
Uses inherited remote Darwin SDK resolution with `tvOS DeviceSupport` and `AppleTVOS.platform`. Registered by `PlatformMacOSX::Initialize` on Apple builds.

## Risks
Legacy ARM variants remain in the list; changes to supported device CPU families require synchronized architecture filtering. Forced creation bypasses triple validation.

## Test/build signals
Validate `remote-tvos` selection for tvOS triples, architecture list ordering for arm64/armv7 devices, and device-support lookup through the inherited base.
