# Research: sources/linux/tools/bootconfig/scripts/ftrace.sh

## Purpose
This script provides helper functions to reset ftrace state before applying boot-time tracing settings. It is meant to be sourced from `bconf2ftrace.sh` when `--init` is requested.

## Important APIs/Data Structures
Exported shell functions include `clear_trace`, `disable_tracing`, `enable_tracing`, `reset_tracer`, `reset_trigger_file`, `reset_trigger`, `reset_events_filter`, `reset_ftrace_filter`, `disable_events`, `clear_synthetic_events`, and `initialize_ftrace`. The functions operate on files relative to the current tracefs directory.

## Control Flow
`initialize_ftrace()` disables tracing, resets the tracer to `nop`, clears event triggers, clears filters, disables events, resets PID filters and graph/function filters when present, clears probe and synthetic event files, resets snapshots, clears trace output, and re-enables tracing.

## Dependencies
The caller must `cd` into the tracefs root or instance directory before invoking these helpers. The script depends on POSIX shell tools such as `grep`, `cut`, `tee`, and redirection to tracefs control files.

## Integration Points
`bconf2ftrace.sh` sources this file and runs `(cd $TRACEFS; initialize_ftrace)` for global initialization. The helpers manipulate the same tracefs state that bootconfig-derived commands later configure.

## Risks
The reset operations are destructive to existing ftrace state. Trigger reset parsing relies on current tracefs text formats. Some files are optional, and the script guards many but not all wildcard expansions; unusual tracefs layouts may produce errors under strict shell settings.

## Test/Build Signals
A practical signal is running initialization in a disposable tracefs environment and verifying that tracing returns to `nop`, events are disabled, filters/triggers are cleared, and tracing is on. No compile step applies because this is a sourced shell library.
