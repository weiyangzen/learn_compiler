# Research: sources/linux/include/trace/events/rpm.h

## Purpose
Defines the `rpm` trace system for runtime PM suspend, resume, idle, usage, return code, and status observations.

## Important APIs/Data Structures
`rpm_internal` backs `rpm_suspend`, `rpm_resume`, `rpm_idle`, and `rpm_usage`. `rpm_return_int` records an integer return value, and `rpm_status` records runtime PM status. Events capture device names, usage count, child count, disable depth, runtime status, request flags, and timestamps where applicable.

## Control Flow
Runtime PM core emits events entering internal operations, when return values are produced, and when status is reported. Trace assignments snapshot device power-management counters and state at the point of transition.

## Dependencies
Includes `linux/ktime.h` and `linux/tracepoint.h`.

## Integration Points
Runtime power debugging uses `rpm:*` events to understand why devices suspend, resume, remain active, or fail runtime PM transitions.

## Risks
Device names and PM counters expose platform topology. Counters are snapshots and can change immediately after tracing. Interpretation requires pairing start/return/status events.

## Test/Build Signals
Build validates device PM field usage. Runtime signals are suspend/resume/idle and return/status events while drivers exercise runtime PM.
