# Research: sources/linux/tools/perf/util/ftrace.h

## Purpose
`ftrace.h` defines the shared state for perf's ftrace command support, including function graph options, filters, target selection, latency histogram settings, and optional BPF-backed latency helpers.

## Important APIs and Data Structures
- `struct perf_ftrace` stores an evlist, target, tracer name, filter lists, graph include/exclude lists, event pairs, profile hash, buffer sizing, inheritance/time-unit flags, latency histogram parameters, and many function-graph display toggles.
- `struct filter_entry` is a variable-length list entry containing a filter name.
- `NUM_BUCKET` defines the latency histogram bucket count.
- When `HAVE_BPF_SKEL` is set, BPF latency lifecycle functions are declared; otherwise inline stubs return `-1`.

## Control Flow
Command code fills `struct perf_ftrace`, prepares filters and graph settings, then calls implementation code elsewhere. Optional BPF latency support follows a prepare/start/stop/read/cleanup sequence; the stubbed version makes unsupported builds fail cleanly at runtime.

## Dependencies
The header includes Linux list support and `target.h`, and forward-declares `evlist`, `hashmap` (misspelled as `hashamp` in one declaration), and `stats`.

## Integration Points
Perf ftrace command implementation uses this as its central configuration object. BPF latency code integrates through the conditional function declarations.

## Risks
The forward declaration typo `struct hashamp;` does not match the `struct hashmap *profile_hash` field and relies on another included header or compilation context to define `struct hashmap`. The many boolean/int graph options increase the chance of inconsistent initialization if the struct is not zeroed. Stub BPF functions returning `-1` require callers to handle unsupported configurations.

## Test and Build Signals
Build both `HAVE_BPF_SKEL` and non-BPF configurations. Runtime tests should cover filter list setup, graph display options, latency bucket handling, and graceful fallback when BPF latency support is unavailable.
