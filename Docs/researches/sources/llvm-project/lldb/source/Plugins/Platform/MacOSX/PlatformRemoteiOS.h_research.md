# Research: sources/llvm-project/lldb/source/Plugins/Platform/MacOSX/PlatformRemoteiOS.h

## Purpose
Declares the remote iOS platform plugin.

## Important APIs/data structures
`PlatformRemoteiOS` derives from `PlatformRemoteDarwinDevice` and declares factory/lifecycle methods, plugin metadata, architecture enumeration, local shared-cache override, and protected directory-name overrides.

## Control flow
The header defines a thin iOS specialization of remote Darwin device behavior, with implementation controlling triple selection and shared-cache policy.

## Dependencies
Includes `PlatformRemoteDarwinDevice`, LLDB forward declarations, LLVM string references, and vector.

## Integration points
Registered by `PlatformMacOSX.cpp` and selected by plugin name `remote-ios`.

## Risks
iOS-specific behavior is split between this class and inherited Darwin device logic, so testing should include both direct plugin metadata and inherited SDK lookup.

## Test/build signals
Compile and runtime checks should verify override signatures, plugin name/description, supported architectures, and `CheckLocalSharedCache`.
