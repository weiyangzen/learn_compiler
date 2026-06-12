# Research: sources/linux/tools/perf/util/evswitch.h

## Purpose
`evswitch.h` declares the state and option macro for perf's switch-on/switch-off event filtering feature.

## Important APIs and Data Structures
- `struct evswitch` stores resolved `on`/`off` evsels, unresolved `on_name`/`off_name` option strings, current `discarding` state, and `show_on_off_events`.
- `evswitch__init` binds names to evsels.
- `evswitch__discard` evaluates whether an event should be discarded.
- `OPTS_EVSWITCH` expands to command-line option definitions for `--switch-on`, `--switch-off`, and `--show-on-off-events`.

## Control Flow
Command code embeds an `evswitch`, includes `OPTS_EVSWITCH` in its option table, initializes after event parsing, then checks each event through `evswitch__discard`.

## Dependencies
The header depends on `stdbool.h`, `stdio.h`, forward declarations for `struct evsel` and `struct evlist`, and the option-definition macros available in command files that use `OPTS_EVSWITCH`.

## Integration Points
It integrates option parsing with runtime event filtering. The macro keeps multiple commands from duplicating switch option declarations.

## Risks
Because `OPTS_EVSWITCH` assumes `OPT_STRING` and `OPT_BOOLEAN` are in scope, inclusion order matters in users. The state object is not self-initializing; callers must zero-initialize it before parsing and initialization.

## Test and Build Signals
Build users of the option macro to catch missing option macro context. Runtime tests should verify the three command-line options and the state transitions implemented in `evswitch.c`.
