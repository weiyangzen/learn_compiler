# Research: sources/llvm-project/lldb/source/Plugins/Platform/MacOSX/PlatformRemoteiOS.cpp

## Purpose
Implements the remote iOS platform plugin.

## Important APIs/data structures
Defines `LLDB_PLUGIN_DEFINE(PlatformRemoteiOS)`, lifecycle registration, iOS triple-based factory selection, supported architecture enumeration, local shared-cache policy, and iOS naming overrides.

## Control flow
Initialization registers `remote-ios` and initializes Darwin base behavior. The factory accepts forced creation or Apple ARM/AArch64/thumb triples with OS Darwin or IOS. `GetSupportedArchitectures` delegates to ARM Darwin architecture helpers for iOS. `CheckLocalSharedCache` returns true to account for iPhone/iPad apps running on Apple Silicon Macs.

## Dependencies
Depends on `PlatformRemoteDarwinDevice`, `PlatformDarwin`, `ArchSpec`, plugin manager, logging, and LLDB module/process headers.

## Integration points
Inherited remote Darwin SDK lookup uses `iOS DeviceSupport` and `iPhoneOS.platform`. The shared-cache override affects how local caches are considered for iOS-like targets.

## Risks
Darwin OS triples are accepted for historical compatibility, which can overlap with other Darwin plugins if triples are vague. Local shared-cache handling is important for Apple Silicon app compatibility.

## Test/build signals
Validate iOS triple auto-selection, forced selection, architecture list, shared-cache behavior, and device-support SDK lookup.
