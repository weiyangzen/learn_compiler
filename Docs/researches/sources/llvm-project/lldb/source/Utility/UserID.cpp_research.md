# Research: sources/llvm-project/lldb/source/Utility/UserID.cpp

## Purpose
Implements stream formatting for LLDB `UserID` values. It gives the ID wrapper a consistent textual representation in LLDB streams.

## Important APIs/Data Structures
The only API defined here is `operator<<(Stream &, const UserID &)`. It calls `uid.GetID()` and prints the value as a fixed-width hexadecimal token inside braces.

## Control Flow
There is no branching. The operator writes to the provided stream and returns it, enabling chained stream output.

## Dependencies
Depends on `UserID.h`, `Stream.h`, LLDB typedefs, and `<cinttypes>` for portable 64-bit formatting.

## Integration Points
Any LLDB diagnostic or dump code that streams a `UserID` uses this formatting path. It integrates with `Stream` rather than C++ iostreams.

## Risks
The fixed format is user-visible and may be consumed by tests. It prints only the raw ID; no resolver or semantic label is involved.

## Test/Build Signals
Tests should confirm exact formatting for zero, small values, and full 64-bit values, and that chained stream insertion still returns the same stream.
