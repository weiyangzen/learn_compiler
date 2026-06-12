# Research: sources/llvm-project/lldb/include/lldb/API/SBEvent.h

## Purpose
`SBEvent` is the public wrapper for LLDB events. It exposes event type, broadcaster identity, event data flavor, C-string payload extraction, and descriptions.

## Important APIs and Data Structures
Constructors create empty, copied, or C-string-backed events. Methods include validity, `GetDataFlavor`, `GetType`, `GetBroadcaster`, `GetBroadcasterClass`, broadcaster matching, `Clear`, `GetCStringFromEvent`, and `GetDescription`. Storage can be an `EventSP` or raw private `Event *`.

## Control Flow
Broadcasters create events, listeners receive them, and clients inspect type and broadcaster metadata before extracting subsystem-specific data through static helper APIs on classes such as breakpoints, debugger, process, target, or threads.

## Dependencies
The header includes `SBDefines.h`, `<cstdio>`, and `<vector>`, and references `SBBroadcaster`, `SBStream`, scripting bridges, and private event types.

## Integration Points
This is a central event transport object for `SBBroadcaster`, `SBListener`, `SBDebugger`, `SBProcess`, `SBTarget`, breakpoints, threads, and watchpoints.

## Risks
Events are often subsystem-specific; using the wrong static extractor can return null or invalid data. Dual ownership representation must be handled carefully. Broadcaster matching differs for pointer and reference APIs, with pointer matching hidden from SWIG.

## Test/Build Signals
Tests should broadcast and receive typed events, verify broadcaster matching, extract string payloads, clear events, and describe valid/invalid events. Header compile and binding generation are signals.
