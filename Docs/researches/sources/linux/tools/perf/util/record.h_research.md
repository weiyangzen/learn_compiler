# Research: sources/linux/tools/perf/util/record.h

## Purpose
`record.h` defines the `record_opts` configuration structure and exposes small APIs used to parse and apply perf record settings.

## Important APIs/data structures
`struct record_opts` aggregates target selection, inheritance, sampling flags, mmap/auxtrace sizes, callchain/user/kernel filters, switch/cgroup/namespace recording options, frequency and interval settings, register masks, clock settings, compression, synthesis controls, control fds, thread synthesis, and off-CPU threshold state. The header exports `record_usage`, `record_options`, `record__parse_freq`, and inline `record_opts__no_switch_events`.

## Control flow
Callers populate `record_opts` from command-line parsing, pass it to configuration routines, and use its fields to configure evsels, mmap behavior, auxtrace, synthesis, and output behavior. `record_opts__no_switch_events` provides a compact way to distinguish an explicit disable from the default state.

## Dependencies
The header depends on time, bools, Linux perf event types, stddef, and `util/target.h`. The implementation side is in `record.c` and broader perf record command code.

## Integration points
`record_opts` is a central contract between option parsing, evlist configuration, recording setup, auxtrace setup, and Python's default evlist configuration path.

## Risks
The structure is large and option interactions are implicit; adding fields requires initializing defaults in every construction site. Boolean `*_set` companions are important for distinguishing default policy from explicit user intent.

## Test/build signals
Signals include option parser coverage, default initialization checks, `record_opts__config` behavior, and perf record runs that exercise auxtrace, switch events, cgroups, namespaces, compression, clock ids, and control fd options.
