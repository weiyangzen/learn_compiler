# Research: sources/linux/include/trace/events/cpuhp.h

## Purpose
This header defines the `cpuhp` trace system for CPU hotplug state machine entry and exit. It records per-CPU transition steps, callbacks, target states, and return values.

## Important APIs/Data Structures
Tracepoints are `cpuhp_enter`, `cpuhp_multi_enter`, and `cpuhp_exit`. They record CPU number, target or state, step index, callback function pointer, and return code. Multi-instance entry accepts a callback with an `hlist_node *` argument.

## Control Flow
CPU hotplug code emits enter events before invoking a state callback and exit after the step completes. Fast assignments store the CPU, target/state, step index, function pointer, and return status; print formats resolve callback symbols with `%ps`.

## Dependencies
It includes `linux/tracepoint.h` and depends on hotplug callback types and `struct hlist_node` being available at use sites.

## Integration Points
The generated `cpuhp:*` events help diagnose online/offline transitions, callback ordering, and failing hotplug steps.

## Risks
Function pointers are diagnostic symbols and may be unavailable or restricted depending on kallsyms settings. The multi-enter event does not record the node pointer, only the callback identity.

## Test/Build Signals
Signals include generated event formats, readable callback symbols in traces, and paired enter/exit records around CPU hotplug operations with correct return codes.
