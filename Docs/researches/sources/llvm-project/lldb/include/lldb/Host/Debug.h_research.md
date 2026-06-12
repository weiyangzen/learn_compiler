# Research: sources/llvm-project/lldb/include/lldb/Host/Debug.h

## Purpose
Declares low-level debug/resume data structures used to describe how threads should continue and why threads stopped.

## Important APIs/Data Structures
`ResumeAction`, `ResumeActionList`, and `ThreadStopInfo`. `ResumeActionList` can append run/stop/step actions, set defaults, query per-thread/default actions, mark signal handling, and clear state.

## Control Flow
A debugger component builds a list of resume actions, optionally adds a default action for all unspecified threads, and later queries by thread ID while tracking whether a signal has been handled. Stop information records thread ID, signal/trap data, and architecture-specific details.

## Dependencies
Uses `lldb/lldb-private.h` and `std::vector`.

## Integration Points
Feeds process/native debugging layers that need a compact resume plan and stop-reason payload independent of a full `Process` object.

## Risks
Default actions use `LLDB_INVALID_THREAD_ID`, so accidental duplicate/default ordering can change resume behavior. Signal-handled bookkeeping must stay aligned with the action vector.

## Test/Build Signals
Unit tests should cover append/default/query behavior, signal-handled flags, clear/reset behavior, and stop-info construction for expected trap forms.
