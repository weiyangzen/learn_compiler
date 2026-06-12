# Research: sources/llvm-project/lldb/source/Plugins/Platform/MacOSX/PlatformRemoteAppleXR.cpp

## Purpose
Implements the remote XROS platform plugin for Apple XR devices.

## Important APIs/data structures
Defines lifecycle registration, `CreateInstance`, static plugin name/description, supported architectures, and XROS device-support/platform names.

## Control flow
The factory accepts forced creation or ARM/AArch64/AArch64_32/thumb Apple triples whose OS is `XROS`. On XR-device builds, non-forced creation is disabled so a local XR environment is not treated as remote. Architecture support currently pushes `arm64-apple-xros` twice.

## Dependencies
Depends on `PlatformRemoteDarwinDevice`, Darwin lifecycle, plugin management, LLDB logging, and LLVM triple classification.

## Integration points
Registered as `remote-xros`, initialized by `PlatformMacOSX.cpp` on Apple builds, and integrated with inherited remote Darwin SDK lookup using `XROS DeviceSupport` and `XROS.platform`.

## Risks
The duplicated `arm64-apple-xros` entry is likely accidental and may affect architecture ranking or display. Future XR architecture variants will require updates to factory and support lists.

## Test/build signals
Validate XROS triple selection, forced creation, plugin metadata, and supported architecture output, including whether duplicate entries are acceptable.
