# Research: sources/linux/tools/verification/rv/src/rv.c

## Purpose

`rv.c` is the top-level CLI for the Linux Runtime Verification tool.

## Important APIs/Data Structures

`main()`, `should_stop()`, and internal command handlers `rv_list()` and `rv_mon()` are the important functions.

## Control Flow

`main()` requires root, selects `list` or `mon`, installs signal handlers for monitor runs, and dispatches. `rv_list()` parses an optional container and calls `ikm_list_monitors()`. `rv_mon()` validates a monitor name and delegates to `ikm_run_monitor()`.

## Dependencies

It depends on signal handling, root privileges, RV utility output, and the in-kernel monitor API.

## Integration Points

It is linked into the `rv` binary by the RV Makefile and is the user-visible entry point for in-kernel monitors.

## Risks

The root check blocks all commands, including list/help paths after initial command validation. Return handling treats zero monitors run as failure.

## Test/Build Signals

Signals include help text, root-permission failure for unprivileged users, `rv list` output, and monitor termination on Ctrl-C.
