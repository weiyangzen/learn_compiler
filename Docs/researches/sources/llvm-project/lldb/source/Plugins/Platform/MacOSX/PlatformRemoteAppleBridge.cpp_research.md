# Research: sources/llvm-project/lldb/source/Plugins/Platform/MacOSX/PlatformRemoteAppleBridge.cpp

## Purpose
Implements the remote BridgeOS platform plugin for Apple bridgeOS device debugging.

## Important APIs/data structures
Defines plugin lifecycle hooks, `CreateInstance`, description, supported architectures, and device support/platform directory names. The class uses `ArchSpec`, LLVM triples, `PluginManager`, and `PlatformRemoteDarwinDevice`.

## Control flow
Initialization registers `remote-bridgeos` and calls `PlatformDarwin::Initialize`; termination unregisters and terminates Darwin. `CreateInstance` accepts forced creation or an Apple `aarch64` BridgeOS triple, with unknown-vendor acceptance only on Apple hosts when not explicitly specified. Supported architecture is `arm64-apple-bridgeos`.

## Dependencies
Depends on Darwin remote-device base behavior, LLDB plugin management, logging, architecture triples, and target/process module headers.

## Integration points
Registered plugin name is provided by the header. `GetDeviceSupportDirectoryName()` returns `BridgeOS DeviceSupport`, and `GetPlatformName()` returns `BridgeOS.platform`, feeding inherited SDK lookup.

## Risks
The platform is narrow by design; non-arm64 bridgeOS targets will not auto-select. Forced creation bypasses triple validation.

## Test/build signals
Tests should cover plugin registration, `platform select remote-bridgeos`, BridgeOS triple matching, and inherited SDK file lookup under BridgeOS device support directories.
