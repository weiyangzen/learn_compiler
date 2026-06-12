# Research: sources/linux/tools/tracing/rtla/src/actions.c

## Purpose
This file implements RTLA threshold/end action management. It parses user action specifications, stores actions dynamically, and performs trace saving, signal delivery, shell commands, or continue behavior when measurement thresholds or session end events occur.

## Important APIs/Data Structures
Public APIs are `actions_init()`, `actions_destroy()`, `actions_add_trace_output()`, `actions_add_signal()`, `actions_add_shell()`, `actions_add_continue()`, `actions_parse()`, and `actions_perform()`. It uses `struct actions` and `struct action` from `actions.h`, plus an internal `actions_new()` growable-array helper.

## Control Flow
`actions_init()` allocates an initial action array and resets flags. `actions_parse()` tokenizes a comma-separated trigger string, recognizes action types (`trace`, `signal`, `shell`, `continue`), validates arguments, and appends the corresponding action. `actions_perform()` walks the action list and executes each action; `continue` sets `continue_flag` and returns immediately so callers can restart tracing.

## Dependencies
It depends on libc allocation/string/signal/process APIs, `trace.h` for `save_trace_to_file()`, and `utils.h` fatal allocation and parsing helpers. Trace-output actions require `trace_output_inst` to be set by the caller.

## Integration Points
`common.c` calls `actions_perform()` for threshold and end actions. Mode parsers in osnoise/timerlat files call `actions_parse()` for `--on-threshold` and `--on-end`; trace-output actions trigger auxiliary trace instances in `run_tool()`.

## Risks
Shell actions execute through `system()` and inherit shell injection risk from user-provided command strings. `actions_parse()` uses `strtok()`, so parsing is destructive on a local copy and does not support escaped commas. `continue` returns before later actions, so action ordering matters.

## Test/Build Signals
Unit-level signals include parsing valid and invalid action strings, freeing shell/trace strings without leaks, signal action with `pid=parent`, and trace-output action failure propagation. Integration signals include `--on-threshold continue` restarting trace instances and `--on-end` firing after stats are printed.
