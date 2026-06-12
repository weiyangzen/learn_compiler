# Research: sources/llvm-project/lldb/tools/debugserver/source/DNBThreadResumeActions.h

## Purpose
`DNBThreadResumeActions.h` declares the action container used to describe how individual debuggee threads should resume, suspend, or step.

## Important APIs and Data Structures
- `DNBThreadResumeActions` owns `std::vector<DNBThreadResumeAction> m_actions`.
- `m_signal_handled` is a mutable vector parallel to `m_actions`.
- Convenience methods append process-wide defaults: `AppendResumeAll()`, `AppendSuspendAll()`, and `AppendStepAll()`.
- Accessors expose raw first element and size through `GetFirst()` and `GetSize()`.

## Control Flow
The header declares constructors for empty, array-backed, and default-action initialization. Inline helpers append default actions by using `INVALID_NUB_THREAD` as the default thread ID. `Clear()` empties both vectors.

## Dependencies
The header includes `<vector>` and `DNBDefs.h`, which defines `DNBThreadResumeAction`, `nub_thread_t`, `nub_state_t`, `nub_addr_t`, `INVALID_NUB_THREAD`, `INVALID_NUB_ADDRESS`, and state constants.

## Integration Points
This type is passed into `MachProcess::Resume()` and stored by `MachProcess` as the active resume plan. It provides a compact representation that can be filled from remote-debugging protocol commands.

## Risks
- `GetFirst()` returns `m_actions.data()` even when empty; callers must consult `GetSize()` before dereferencing.
- Raw pointer exposure means callers can observe storage invalidation after later vector mutation.
- The class does not provide synchronization; it assumes use from a coordinated process-control context.

## Test and Build Signals
Compile signals include availability of `DNBThreadResumeAction` and state constants from `DNBDefs.h`. Runtime tests should validate empty behavior, append helpers, clearing, default-action fallback, and pointer/size consistency.
