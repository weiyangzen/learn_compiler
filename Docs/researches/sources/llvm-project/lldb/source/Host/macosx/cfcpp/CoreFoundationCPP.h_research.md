# Research: sources/llvm-project/lldb/source/Host/macosx/cfcpp/CoreFoundationCPP.h

## Purpose
Acts as the umbrella include for LLDB's CoreFoundation C++ helper wrappers.

## Important APIs/Data Structures
- Includes `CFCBundle`, `CFCData`, `CFCMutableArray`, `CFCMutableDictionary`, `CFCMutableSet`, `CFCReleaser`, and `CFCString`.
- Provides no additional runtime code; it is an aggregation point.

## Control Flow
There is no executable control flow. Including this header pulls in all wrapper declarations.

## Dependencies
Depends on the local CoreFoundationCPP wrapper headers and therefore on CoreFoundation availability.

## Integration Points
Used by macOS code that wants the full wrapper set without including each helper individually.

## Risks
Umbrella inclusion increases compile-time coupling and exposes Apple-only CoreFoundation types broadly. Header path assumptions must match the installed/include layout.

## Test/Build Signals
The main signal is successful compilation in macOS builds and installed-header include tests that use the umbrella path.
