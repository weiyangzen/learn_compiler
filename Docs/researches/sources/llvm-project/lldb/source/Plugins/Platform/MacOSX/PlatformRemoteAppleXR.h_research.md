# Research: sources/llvm-project/lldb/source/Plugins/Platform/MacOSX/PlatformRemoteAppleXR.h

## Purpose
Declares the remote XROS platform plugin.

## Important APIs/data structures
`PlatformRemoteAppleXR` derives from `PlatformRemoteDarwinDevice` and exposes static factory/lifecycle methods, plugin metadata, `GetSupportedArchitectures`, and protected directory-name overrides.

## Control flow
The interface is a thin specialization point over remote Darwin device behavior; implementation handles XROS triple matching and device-support naming.

## Dependencies
Includes only `PlatformRemoteDarwinDevice`, relying on inherited declarations for LLDB and LLVM types.

## Integration points
Used by MacOSX platform initialization and plugin lookup for `remote-xros`.

## Risks
The header has fewer explicit includes than sibling headers, so it relies on transitive availability from the base header.

## Test/build signals
Compile checks should cover standalone inclusion through normal build paths. Runtime checks should verify `remote-xros` metadata and architecture enumeration.
