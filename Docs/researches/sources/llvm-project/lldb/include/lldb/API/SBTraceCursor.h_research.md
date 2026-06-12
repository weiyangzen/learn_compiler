# Research: sources/llvm-project/lldb/include/lldb/API/SBTraceCursor.h

## Purpose
`SBTraceCursor` is the public iterator over trace items. It can move forward/backward, seek by offset or ID, and expose trace item kind, errors, events, instructions, load addresses, CPU, and execution context.

## Important APIs/Data Structures
Methods include `SetForwards`, `IsForwards`, `Next`, `HasValue`, `GoToId`, `HasId`, `GetId`, `Seek`, `GetItemKind`, `IsError`, `GetError`, `IsEvent`, `GetEventType`, `GetEventTypeAsString`, `IsInstruction`, `GetLoadAddress`, `GetCPU`, `GetExecutionContext`, `IsValid`, and `operator bool`. It wraps `TraceCursorUP`.

## Control Flow
Clients obtain a cursor from `SBTrace`, set direction, iterate with `Next`, and branch based on item kind to read instruction, event, or error fields.

## Dependencies
Includes `SBDefines.h`, `SBError.h`, and `SBExecutionContext.h`; uses trace item/event enums and cursor ownership.

## Integration Points
Consumes data from `SBTrace` and maps trace items back to execution context for target/process/thread/frame-aware clients.

## Risks
Cursor validity and item value state are distinct; clients must call `HasValue`. Trace IDs may not exist, and CPU/event data can be unavailable for some trace formats.

## Test/Build Signals
Tests should cover forward/backward iteration, seek and ID navigation, error/event/instruction item decoding, invalid cursors, and execution context retrieval.
