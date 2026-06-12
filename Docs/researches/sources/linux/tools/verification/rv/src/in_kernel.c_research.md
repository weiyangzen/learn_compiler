# Research: sources/linux/tools/verification/rv/src/in_kernel.c

## Purpose

`in_kernel.c` implements listing, configuring, tracing, and running kernel Runtime Verification monitors through tracefs.

## Important APIs/Data Structures

Public APIs are `ikm_list_monitors()` and `ikm_run_monitor()`. Important helpers cover enable/reactor files, monitor discovery, trace event registration, event/error handlers, and per-monitor argument parsing.

## Control Flow

Monitor listing reads `rv/available_monitors`, resolves nested container names, reads enable and description files, and prints status. Running a monitor resolves its full name, verifies it is disabled, parses options, optionally switches reactor and sets up a trace instance, enables the monitor, drains trace events until `should_stop()`, then disables and restores reactor state.

## Dependencies

It depends on tracefs file helpers, libtraceevent field access/formatting, RV trace helpers, POSIX directory scanning, getopt, and the kernel RV tracefs layout.

## Integration Points

`rv.c` delegates `rv list` and `rv mon` to this file; `trace.c` supplies trace instance lifecycle and event iteration callbacks.

## Risks

Tracefs text parsing assumes expected newline and format strings. Global config flags are not reset per monitor invocation. Reactor restore is best-effort on error paths.

## Test/Build Signals

Runtime signals are correct `rv list` output, monitor enable/disable under tracefs, optional `-t` event tables, and clean shutdown on SIGINT/SIGTERM.
