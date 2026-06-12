# Research: sources/llvm-project/lldb/source/Breakpoint/BreakpointID.cpp

## Purpose

`BreakpointID.cpp` implements parsing, formatting, and validation for LLDB breakpoint identifiers and breakpoint names. It defines canonical forms such as `1` and `1.2`, range specifier recognition, and name validity rules.

## Important APIs and Data Structures

- `BreakpointID` stores `m_break_id` and `m_location_id`.
- Range specifiers are `-`, `to`, `To`, and `TO`.
- Public helpers include `IsRangeIdentifier()`, `IsValidIDExpression()`, `GetRangeSpecifiers()`, `GetDescription()`, `GetCanonicalReference()`, `ParseCanonicalReference()`, and `StringIsBreakpointName()`.

## Control Flow

Canonical parsing rejects empty input, consumes an initial integer breakpoint ID, optionally consumes a period followed by a location integer, and requires the entire input to be consumed. Formatting mirrors that grammar and prints `<invalid>` for invalid breakpoint IDs. Name validation rejects empty strings, requires a leading alphabetic character or underscore, and rejects `.`, `-`, and spaces.

## Dependencies

The file depends on `Breakpoint`, `BreakpointID`, `Status`, `Stream`, LLVM `StringRef`, and standard optional support.

## Integration Points

Breakpoint command parsing, breakpoint list expansion, and user-facing descriptions use this file to normalize IDs and validate names. `BreakpointIDList` relies on these helpers for range parsing and name detection.

## Risks

The grammar is intentionally strict; accepting extra suffix text or mixed names/IDs would affect command behavior. Name validation shares syntax space with ID ranges, so loosening it can make command parsing ambiguous.

## Test/Build Signals

Build signals include compilation with LLDB ID constants. Runtime signals include parsing valid and invalid canonical references, formatting IDs, recognizing every range token, and rejecting invalid breakpoint names with useful `Status` errors.
