# Research: sources/llvm-project/lldb/test/API/commands/watchpoints/step_over_watchpoint/main.c

## Purpose
This C inferior supplies read and write operations on globals for LLDB step-over watchpoint tests.

## Important APIs/Data Structures
Important globals are `g_watch_me_read`, `g_watch_me_write`, and `g_temp`. Functions include `watch_read`, `watch_write`, `read_watchpoint_testing`, `watch_breakpoint_testing`, and `main`.

## Control Flow
`main` calls `read_watchpoint_testing` and `watch_breakpoint_testing`. The read path calls `watch_read` at a marked breakpoint and then reads `g_watch_me_read` again. The write path calls `watch_write` at a marked breakpoint and then writes `g_watch_me_write` again.

## Dependencies
No external headers are required; the file uses plain C globals and functions.

## Integration Points
Driven by `TestStepOverWatchpoint.py`, which breaks on the two marker comments and installs watchpoints on the named globals.

## Risks
- Moving marker comments changes breakpoint discovery.
- Optimizing away globals or calls would undermine stepping/watchpoint behavior, so build settings must preserve usable debug code.
- Changing the number of watched accesses changes the expected single-hit stepping checks.

## Test and Build Signals
- C compilation succeeds.
- LLDB can step over both read and write paths and observe watchpoint stops.
