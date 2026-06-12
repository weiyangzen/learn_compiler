# Research: sources/llvm-project/lldb/include/lldb/Breakpoint/BreakpointID.h

## Purpose
Defines the compact identifier for a breakpoint and optional breakpoint location. It is the canonical value type behind command-line references such as a breakpoint number or breakpoint-location pair.

## Important APIs/Data Structures
`BreakpointID` stores `m_break_id` and `m_location_id`. It exposes getters/setters, equality, `GetDescription`, `GetCanonicalReference`, `ParseCanonicalReference`, range/ID-expression validators, range specifiers, and `StringIsBreakpointName` for distinguishing symbolic names from numeric IDs.

## Control Flow
Command parsing turns text into `BreakpointID` values through canonical parsing and validation helpers. Later command code uses the stored breakpoint and location IDs to find concrete `Breakpoint` or `BreakpointLocation` objects.

## Dependencies
Depends on LLDB private types, `Status`, `Stream`, `llvm::StringRef`, `llvm::ArrayRef`, and `std::optional`. It is intentionally independent of `Breakpoint` ownership.

## Integration Points
Used by `BreakpointIDList`, breakpoint command parsers, `BreakpointLocationCollection`, and any API that needs stable breakpoint-location references. Canonical formatting keeps command output and saved references consistent.

## Risks
Parsing ambiguity between names, ranges, breakpoint IDs, and location IDs is the main risk. Invalid IDs use `LLDB_INVALID_BREAK_ID`, so callers must not treat missing location IDs as real locations.

## Test/Build Signals
Command parser and breakpoint-listing tests should cover canonical ID strings, malformed names, ranges, and breakpoint-location references. Header build signal is broad because many breakpoint APIs include this type.
