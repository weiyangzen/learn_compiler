# Research: sources/llvm-project/lldb/tools/lldb-dap/ProgressEvent.h

## Purpose
This header declares the classes that model and report throttled DAP progress events for lldb-dap.

## Important APIs/Data Structures
- `ProgressEventType` enumerates start, update, and end.
- `ProgressEvent` stores progress ID, message, type, optional percentage, timestamps, and reported state.
- `ProgressEventManager` maintains the start event and latest update for one progress ID.
- `ProgressEventReporter` maps progress IDs to managers, queues delayed starts, and owns a background reporting thread.
- `ProgressEventReportCallback` is the adapter-provided reporting hook.

## Control Flow
The public flow is `ProgressEventReporter::Push`, which creates a start manager or updates an existing one. Managers decide when to report through the callback, while the reporter thread periodically drains delayed starts.

## Dependencies
The header depends on C++ atomic, chrono, mutex, optional, queue, thread, map/shared pointer through used types, and LLVM JSON. It intentionally exposes callback-based reporting instead of direct adapter transport dependencies.

## Integration Points
LLDB progress callbacks or adapter operations use this header to publish progress. `ToJSON` results are sent as protocol events through the adapter's normal event channel.

## Risks
Callbacks execute while reporting logic is active, so callback implementations must avoid reentrant misuse. The reporter is non-copyable/non-movable due to thread and synchronization ownership. Header consumers must include it in code that can link against the `.cpp` implementation.

## Test/Build Signals
Header build coverage should validate the class declarations across translation units. Behavioral tests should focus on reporter lifecycle, throttling, and JSON output in `ProgressEvent.cpp`.
