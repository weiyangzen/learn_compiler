# Research: sources/llvm-project/lldb/source/Host/macosx/cfcpp/CFCData.cpp

## Purpose
Implements `CFCData`, a RAII wrapper around `CFDataRef` plus serialization from CoreFoundation property lists.

## Important APIs/Data Structures
- `CFCData` derives from `CFCReleaser<CFDataRef>`.
- `GetLength()` returns `CFDataGetLength` or zero.
- `GetBytePtr()` returns `CFDataGetBytePtr` or null.
- `Serialize()` calls `CFPropertyListCreateData` with requested format/options.

## Control Flow
Construct/copy/assignment use `CFCReleaser` retain semantics. Accessors check whether a CFData object is held before calling CoreFoundation. Serialization wraps the created data in `CFCData`, transferring ownership to the RAII object.

## Dependencies
Depends on `CFCData.h` and CoreFoundation property-list/data APIs.

## Integration Points
Used by macOS host code needing to turn property lists into byte buffers while avoiding manual `CFRelease` calls.

## Risks
`GetBytePtr` returns a pointer whose lifetime is tied to the wrapped `CFDataRef`. Serialization errors are not exposed in detail if CoreFoundation returns null.

## Test/Build Signals
Tests should serialize simple property lists, verify byte length/content, and check null-wrapper accessors. Build requires CoreFoundation.
