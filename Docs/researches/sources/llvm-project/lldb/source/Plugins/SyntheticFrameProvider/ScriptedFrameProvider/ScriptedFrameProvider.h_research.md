# Research: sources/llvm-project/lldb/source/Plugins/SyntheticFrameProvider/ScriptedFrameProvider/ScriptedFrameProvider.h

## Purpose
Declares the scripting-backed synthetic frame provider.

## Important APIs/data structures
`ScriptedFrameProvider` inherits `SyntheticFrameProvider`, defines plugin name `ScriptedFrameProvider`, and declares `CreateInstance`, lifecycle methods, description/priority accessors, and `GetFrameAtIndex`. It stores a `ScriptedFrameProviderInterfaceSP` and a reference to `ScriptedFrameProviderDescriptor`.

## Control flow
The plugin manager uses `CreateInstance` to create providers for a stack frame list and descriptor. Instance methods forward description, priority, and frame construction to the script interface.

## Dependencies
Includes `SyntheticFrameProvider`, scripted metadata, status, LLDB forward declarations, and LLVM error support.

## Integration points
Used by LLDB's synthetic frame provider registry and script interpreter infrastructure.

## Risks
The descriptor is held by reference, so consumers must ensure stable ownership. Null interface handling is present in accessors, but frame retrieval reports an error if uninitialized.

## Test/build signals
Header changes should compile against `SyntheticFrameProvider` virtual methods. Tests should verify plugin name, descriptor lifetime assumptions, and expected-error behavior.
