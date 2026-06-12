# Research: sources/linux/tools/perf/util/evswitch.c

## Purpose
`evswitch.c` implements event-driven filtering for perf streams. It lets commands discard samples until a configured switch-on event appears and resume discarding after a configured switch-off event appears.

## Important APIs and Data Structures
- `evswitch__init` resolves `on_name` and `off_name` into `struct evsel *` pointers using an evlist.
- `evswitch__discard` updates `discarding` state and returns whether the current event should be skipped.
- `evswitch__fprintf_enoent` prints a consistent diagnostic when a named switch event is absent.
- The core state lives in `struct evswitch` from `evswitch.h`.

## Control Flow
Initialization looks up the optional switch-on event first; if present, initial state is `discarding = true` until that event is seen. It then looks up the optional switch-off event. During event processing, `evswitch__discard` checks the current evsel against the active on/off markers, toggles `discarding`, and optionally hides the marker events themselves unless `show_on_off_events` is set.

## Dependencies
The implementation depends on `evlist__find_evsel_by_str`, `struct evsel` identity comparisons, standard `errno` values, and `FILE *` diagnostics.

## Integration Points
Perf commands that support `--switch-on`, `--switch-off`, and `--show-on-off-events` initialize this object after evlist construction and call `evswitch__discard` while consuming events.

## Risks
The feature compares evsel object identity, so it depends on event lookup returning the exact evsel used later in processing. Missing event names fail initialization. Hiding the on/off marker events changes visible output and must stay aligned with command-line semantics.

## Test and Build Signals
Useful tests construct evlists with present and absent switch events, verify initial discard state, and check event visibility with and without `show_on_off_events`. Build signals are simple because the file has narrow dependencies.
