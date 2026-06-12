# Research: sources/llvm-project/lldb/source/Plugins/Platform/MacOSX/PlatformRemoteDarwinDevice.h

## Purpose
Declares the common base class for remote Darwin device platforms.

## Important APIs/data structures
`PlatformRemoteDarwinDevice` derives from `PlatformDarwinDevice` and declares status reporting, symbol-file lookup, shared-module resolution, Clang module SDK option injection, SDK-file lookup, and SDK-index helpers. State includes build/update text and cached SDK indices.

## Control flow
The class presents a shared module lookup pipeline for subclasses while requiring subclasses to provide platform-specific directory names through inherited virtuals.

## Dependencies
Includes Darwin device base, `FileSpec`, `Status`, `XcodeSDK`, `SmallVector`, LLVM filesystem/version utilities, and standard synchronization/string/vector headers.

## Integration points
Base class for all remote Apple device platform plugins in this group. It supplies iPhoneOS-style Clang module options and SDK resolution used by subclasses.

## Risks
The fixed Clang SDK type is `iPhoneOS`, which may be generalized by base behavior elsewhere but is notable for non-iOS subclasses. Cached indices rely on the SDK info vector's storage.

## Test/build signals
Compile validation should cover subclass overrides. Runtime validation should inspect `platform status`, symbol-file lookup, and module resolution against multiple device support roots.
