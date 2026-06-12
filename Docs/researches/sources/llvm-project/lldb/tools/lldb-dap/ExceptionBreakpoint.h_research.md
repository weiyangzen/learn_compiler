# Research: sources/llvm-project/lldb/tools/lldb-dap/ExceptionBreakpoint.h

## Purpose
Declares the wrapper for LLDB exception breakpoints exposed through DAP exception filters.

## Important APIs/data structures
Defines `ExceptionKind` (`catch` or `throw`) and class `ExceptionBreakpoint`, which stores DAP reference, filter ID, label, LLDB language, kind, and `SBBreakpoint`.

## Control flow
The API supports setting with optional condition, clearing, and retrieving ID/filter/label for request handling and stop-reason mapping.

## Dependencies
Uses DAP forward declarations, protocol types, LLDB breakpoint/language enums, LLVM `StringRef`, and standard strings.

## Integration points
Instances live in `DAP::exception_breakpoints`, populated by language support probing and consumed by exception breakpoint requests/events.

## Risks
Filter IDs are protocol-visible; changing them can break client configurations. The default value is false, so clients must explicitly enable filters.

## Test/build signals
Build checks LLDB enum/API compatibility. Tests should assert advertised filters map to installed breakpoints and labels show in exception stops.
