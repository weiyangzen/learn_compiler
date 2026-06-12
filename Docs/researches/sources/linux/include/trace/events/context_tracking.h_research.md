# Research: sources/linux/include/trace/events/context_tracking.h

## Purpose
This header defines the `context_tracking` trace system for transitions between kernel and userspace context tracking. It provides events for entering and exiting userspace from the kernel's perspective.

## Important APIs/Data Structures
The `context_tracking_user` event class contains a dummy integer field solely to satisfy trace event macro requirements. `user_enter` marks the kernel resuming to userspace; `user_exit` marks userspace entering the kernel.

## Control Flow
Context tracking code emits these events around exception or syscall boundaries. The dummy argument is stored but the print format intentionally emits an empty string, making the event timing and name the primary payload.

## Dependencies
It includes `linux/tracepoint.h`.

## Integration Points
The generated `context_tracking:user_enter` and `context_tracking:user_exit` events integrate with scheduler, RCU, and tracing diagnostics that need precise userspace/kernel boundary markers.

## Risks
The event payload is intentionally minimal; consumers must rely on timestamps, CPU, task context, and event names rather than fields. Because these transitions can be frequent, enabling the events can add overhead.

## Test/Build Signals
Signals include generated `user_enter` and `user_exit` format files, successful event class expansion with the dummy argument, and runtime traces around syscall/exception transitions.
