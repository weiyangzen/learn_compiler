# Research: sources/linux/samples/user_events/example.c

## Purpose
Demonstrate registering and writing a Linux `user_events` trace event from user space.

## Important APIs/Data Structures
Uses `/sys/kernel/tracing/user_events_data`, `struct user_reg`, `DIAG_IOCSREG`, an enable bit stored in global `enabled`, and `writev` with a write index plus payload.

## Control Flow
Main opens the tracing data file, registers event command `test u32 count`, builds an iovec containing the write index and a `u32 count`, then repeatedly waits for Enter. If the kernel-updated enable bit is set, it writes the event and increments count.

## Dependencies
Requires user_events kernel support, tracing filesystem mounted, and permission to open `user_events_data`.

## Integration Points
Integrates user_events registration ioctls, shared enable-bit memory, and vectored event writes.

## Risks
The open result is not checked before ioctl. The infinite loop requires manual termination.

## Test/Build Signals
Builds as `example`; runtime success prints that data was written when a listener attaches to the event.
