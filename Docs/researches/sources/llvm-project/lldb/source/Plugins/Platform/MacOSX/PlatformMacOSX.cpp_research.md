# Research: sources/llvm-project/lldb/source/Plugins/Platform/MacOSX/PlatformMacOSX.cpp

## Purpose
Implements the local macOS user platform plugin and coordinates initialization of related Darwin remote/simulator/kernel platform plugins.

## Important APIs/data structures
Defines `LLDB_PLUGIN_DEFINE(PlatformMacOSX)`, lifecycle methods, `GetSDKDirectory`, `GetSupportedArchitectures`, `GetSharedModule`, and platform/device-support naming overrides. It uses `XcodeSDK`, `HostInfo`, `Progress`, `ModuleSpec`, and `ArchSpec`.

## Control flow
Initialization starts Darwin and remote Apple platform plugins, then registers the host platform plugin and, on Apple hosts, installs a `PlatformMacOSX` instance as the host platform. `CreateInstance` deliberately returns null because remote macOS is handled by `PlatformRemoteMacOSX`. SDK lookup reads the executable object file SDK version, tries a matching Xcode SDK path, then falls back to `HostInfo::GetSDKRoot`. Shared-module lookup uses the local cache, falls back from `x86_64h` to `x86_64`, then searches bundle executable paths.

## Dependencies
Depends on Darwin platform classes, remote Apple platform files, optional Apple-only simulator/kernel plugins, `HostInfo`, `ObjectFile`, `ModuleList`, and filesystem helpers.

## Integration points
Owns high-level initialization ordering for many MacOSX platform plugins and returns `MacOSX.platform` plus `macOS DeviceSupport` names used by Darwin SDK discovery.

## Risks
SDK path construction appears to test the Xcode contents `FileSpec` rather than the formatted SDK path, so SDK-version matching may not behave as intended. Initialization ordering must remain paired with reverse termination.

## Test/build signals
Validate host platform selection on Apple, plugin registration on all builds, supported architectures on Intel and Apple Silicon, SDK fallback behavior, and `x86_64h` module fallback.
