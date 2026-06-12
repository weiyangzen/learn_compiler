# Research: sources/llvm-project/lldb/tools/lldb-dap/ProgressEvent.cpp

## Purpose
This file implements progress-event filtering and throttling for lldb-dap so the adapter reports meaningful long-running progress to DAP clients without flooding the UI.

## Important APIs/Data Structures
- `ProgressEvent::Create` validates and deduplicates start/update/end events.
- `ProgressEvent::ToJSON` builds DAP `progressStart`, `progressUpdate`, and `progressEnd` events.
- `ProgressEvent::Report` enforces minimum reporting times.
- `ProgressEventManager` tracks one progress ID's start and most recent update.
- `ProgressEventReporter` owns all active managers, queues unreported starts, and runs a periodic reporting thread.
- Delay constants are one second for start reporting and 250 ms between updates.

## Control Flow
Creating an event classifies it by `completed` and `total`: zero is start, equal to total is end, otherwise update. Starts are delayed to avoid flashing short operations; updates are delayed relative to the previous report and capped at 99 percent; ends report immediately. The reporter thread periodically tries to report delayed starts, while `Push` creates or updates a manager under a mutex and erases finished managers.

## Dependencies
The file depends on `ProgressEvent.h`, `JSONUtils.h` for event objects and safe strings, LLVM JSON/error handling, and C++ chrono/thread/mutex primitives.

## Integration Points
The adapter can wire LLDB progress callbacks into `ProgressEventReporter::Push`, and the report callback sends the serialized DAP event over the protocol connection. Event names and bodies follow DAP progress event conventions.

## Risks
The reporter thread captures by reference in the constructor lambda, so object lifetime and shutdown ordering are important. Short operations that finish before their start event reports are intentionally suppressed, which can hide very quick progress. Equality deduplication rounds by event fields, so different raw progress values can be dropped if they map to the same percentage/message.

## Test/Build Signals
Tests should cover unnamed start suppression, update-without-start rejection, delayed start reporting, immediate end reporting, deduplication, manager cleanup, and thread shutdown. Build coverage requires JSON helpers and standard threading support.
