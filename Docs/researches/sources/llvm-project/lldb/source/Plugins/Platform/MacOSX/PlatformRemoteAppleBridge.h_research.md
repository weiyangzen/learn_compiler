# Research: sources/llvm-project/lldb/source/Plugins/Platform/MacOSX/PlatformRemoteAppleBridge.h

## Purpose
Declares the remote BridgeOS LLDB platform class.

## Important APIs/data structures
`PlatformRemoteAppleBridge` derives from `PlatformRemoteDarwinDevice` and declares plugin factory/lifecycle methods, plugin metadata, supported architecture enumeration, and protected SDK/platform name overrides.

## Control flow
The header establishes the polymorphic contract implemented in the `.cpp`: plugin construction, selection metadata, and Darwin remote SDK directory naming.

## Dependencies
Includes the remote Darwin device base, `FileSpec`, LLDB forward declarations, and LLVM string references.

## Integration points
Consumed by `PlatformMacOSX.cpp` initialization and by the plugin manager under the `remote-bridgeos` name.

## Risks
All connection and module-resolution behavior is inherited, so BridgeOS-specific behavior is limited to architecture/platform naming.

## Test/build signals
Compile checks should verify inheritance and overrides. Runtime checks should validate plugin name, description, and supported architecture list.
