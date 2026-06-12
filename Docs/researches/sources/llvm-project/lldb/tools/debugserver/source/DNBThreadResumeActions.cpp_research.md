# Research: sources/llvm-project/lldb/tools/debugserver/source/DNBThreadResumeActions.cpp

## Purpose
`DNBThreadResumeActions.cpp` implements a container for per-thread and default resume actions. It records whether threads should run, stop, step, carry a signal, or use a resume address during a process resume operation.

## Important APIs and Data Structures
- Constructors initialize empty actions, copy an input action array, or install a default action.
- `Append()` and `AppendAction()` add `DNBThreadResumeAction` entries and parallel `m_signal_handled` state.
- `GetActionForThread(tid, default_ok)` returns an exact match or the default `INVALID_NUB_THREAD` action when allowed.
- `NumActionsWithState(state)` counts actions in a requested `nub_state_t`.
- `SetDefaultThreadActionIfNeeded(action, signal)` installs a default only when none exists.
- `SetSignalHandledForThread(tid)` marks matching action entries as signal-handled.

## Control Flow
The constructors initialize both vectors in lockstep. Lookup scans the action vector linearly; if no exact match is found and fallback is enabled, it recurses once to find the default action. Default insertion appends an `INVALID_NUB_THREAD` action. Signal-handled updates scan all actions and set the mutable parallel flag for matching thread IDs.

## Dependencies
The implementation includes `DNBThreadResumeActions.h`, which brings in `DNBDefs.h` and `<vector>`.

## Integration Points
`MachProcess` stores `DNBThreadResumeActions m_thread_actions` and receives actions through `Resume(const DNBThreadResumeActions &)`. The class is a bridge between protocol-level resume requests and Mach thread state changes.

## Risks
- `m_actions` and `m_signal_handled` must stay the same length; all mutating methods in this file maintain that invariant, but direct future edits need to preserve it.
- Lookup is linear, which is acceptable for small thread counts but could be noticeable with many actions.
- `SetSignalHandledForThread` is `const` and mutates a `mutable std::vector<bool>`, so logical constness hides state changes.
- The signal-handled flags are written but no read API appears in the listed files.

## Test and Build Signals
Behavioral tests should cover exact lookup, default fallback, no-default lookup, vector sizes after each append path, default insertion idempotence, and state counting. Integration tests should exercise resume requests containing both specific and default thread actions.
