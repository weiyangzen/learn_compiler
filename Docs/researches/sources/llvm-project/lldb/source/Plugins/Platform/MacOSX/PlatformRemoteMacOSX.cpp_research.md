# Research: sources/llvm-project/lldb/source/Plugins/Platform/MacOSX/PlatformRemoteMacOSX.cpp

## Purpose
Implements the remote macOS user platform plugin.

## Important APIs/data structures
Defines lifecycle registration for `remote-macosx`, factory selection from architecture triples, supported architecture enumeration, and macOS device-support/platform naming.

## Control flow
The factory accepts forced creation or Apple/unknown-on-Apple vendor triples with OS Darwin or MacOSX, plus unknown OS on Apple hosts when unspecified. Supported architectures include ARM macOS, x86_64 macOS, Mac Catalyst, and iOS-on-Apple-Silicon triples.

## Dependencies
Depends on `PlatformRemoteDarwinDevice`, `HostInfo`, `ArchSpec`, plugin manager, and LLDB logging.

## Integration points
Registered by `PlatformMacOSX::Initialize`; used when remote macOS debugging is selected. Inherited SDK lookup uses `macOS DeviceSupport` and `MacOSX.platform`.

## Risks
Architecture compatibility is intentionally broad to cover translated and iOS-on-macOS cases; this can affect auto-selection when triples are underspecified.

## Test/build signals
Validate forced and triple-based creation, unknown vendor/OS behavior on Apple builds, and supported architecture output on macOS remote targets.
