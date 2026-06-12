# Research: sources/linux/include/linux/pid_types.h

## Purpose
`pid_types.h` defines the shared PID type enumeration used by task and PID APIs.

## Important APIs/Data Structures
- `enum pid_type` defines `PIDTYPE_PID`, `PIDTYPE_TGID`, `PIDTYPE_PGID`, `PIDTYPE_SID`, and `PIDTYPE_MAX`.
- The file forward-declares `struct pid_namespace` and `init_pid_ns`.

## Control Flow
There is no runtime flow. The enum values index PID task lists and select which identifier namespace mapping is requested.

## Dependencies
The header is standalone aside from its include guard and is included by `pid.h` and scheduler/process code needing PID type selectors.

## Integration Points
It integrates thread IDs, thread group IDs, process group IDs, and session IDs into one common selector used by `struct pid`, task helpers, and signal/session management code.

## Risks
The enum order is used as an array index in `struct pid::tasks[PIDTYPE_MAX]`, so changing order or inserting values has broad ABI-internal consequences. All switch statements and task-list users must handle any new PID type.

## Test/Build Signals
Build signals include all process-management users. Runtime signals are indirect: correct task lookup and iteration by PID, TGID, PGID, and SID.
