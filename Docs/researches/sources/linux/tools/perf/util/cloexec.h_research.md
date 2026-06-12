# Research: sources/linux/tools/perf/util/cloexec.h

## Purpose
Declares the helper that returns the usable `perf_event_open` close-on-exec flag.

## Important APIs/data structures
Exports `unsigned long perf_event_open_cloexec_flag(void)`.

## Control flow
The header contains no logic; the implementation probes once and caches the result.

## Dependencies
No external includes are needed beyond the guard.

## Integration points
Included by perf event-opening code that needs a kernel-compatible flag mask.

## Risks
Callers should not assume the return is nonzero. They must combine it with other flags only after retrieval.

## Test/build signals
Header build coverage is simple; runtime behavior is in `cloexec.c`.
