# Research: sources/llvm-project/lldb/source/Plugins/Platform/MacOSX/PlatformRemoteMacOSX.h

## Purpose
Declares the remote macOS platform class.

## Important APIs/data structures
`PlatformRemoteMacOSX` virtually derives from `PlatformRemoteDarwinDevice` and declares factory/lifecycle methods, static metadata, supported architecture enumeration, and protected directory-name overrides.

## Control flow
The virtual base inheritance supports composition with other Darwin remote behavior if needed, while the implementation supplies platform filtering and naming.

## Dependencies
Includes remote Darwin device base, `FileSpec`, `Status`, LLDB forward declarations, LLVM string references, and standard string/vector headers.

## Integration points
Used by `PlatformMacOSX.cpp` and the plugin manager under `remote-macosx`.

## Risks
Virtual inheritance makes constructor/base initialization assumptions more sensitive than sibling simple inheritance classes.

## Test/build signals
Compile checks should ensure virtual base construction remains valid. Runtime checks should verify plugin metadata and architecture list output.
