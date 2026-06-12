# Research: sources/linux/arch/um/drivers/harddog.h

## Purpose
Public interface for the UML watchdog helper process bridge.

## Important APIs/data structures
Declares `start_watchdog`, `stop_watchdog`, and `ping_watchdog`.

## Control flow
Kernel-side watchdog file operations in `harddog_kern.c` use these functions to launch, stop, and tick the host helper from process context.

## Dependencies
Tied to `harddog_user.c` and optionally its export shim in `harddog_user_exp.c`.

## Integration points
Acts as the shared header between the misc watchdog device implementation and the host-side helper launcher.

## Risks
The interface is tiny, so any semantic change to return values or ownership rules would immediately break the caller.

## Test/build signals
Build signals are direct. Runtime signals are successful `/dev/watchdog` open, keepalive writes, and helper termination on close.
