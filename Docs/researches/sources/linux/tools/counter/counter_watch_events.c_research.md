# Research: sources/linux/tools/counter/counter_watch_events.c

## Purpose
`counter_watch_events.c` is a configurable CLI for watching Linux counter subsystem events from a selected counter device.

## Important APIs/Data Structures
It uses `struct counter_watch`, `struct counter_event`, counter component/event/scope enum name tables, and counter ioctls. CLI parsing is based on `getopt_long()` with options for device, event, scope, component type, parent, channel, and event count.

## Control Flow
The program parses options into a `counter_watch`, opens the selected device, prints the watch, adds/enables it through ioctls, then reads and prints events until the requested count is reached or forever. It validates numeric arguments and prints usage for invalid invocations.

## Dependencies
It depends on Linux counter UAPI headers, libc option parsing, counter character devices under `/dev`, and appropriate permissions.

## Integration Points
Built by the counter Makefile, it is a practical test and diagnostic tool for counter drivers and event watch configuration.

## Risks
CLI argument combinations must match the target counter's component topology. Name arrays must remain aligned with UAPI enum values. Device reads can block indefinitely if no matching events occur.

## Test/Build Signals
Build validation comes from `make -C tools/counter`. Runtime signals include successful ioctl setup and event output from real or test counter devices.
