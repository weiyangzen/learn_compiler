# Research: sources/linux/tools/perf/util/sample-raw.c

## Purpose
`sample-raw.c` selects architecture/vendor-specific raw sample dump handlers for trace events based on metadata stored in a perf.data environment.

## Important APIs/data structures
The public function is `evlist__init_trace_event_sample_raw`. It sets `evlist->trace_event_sample_raw` to an architecture-specific callback when a supported platform is detected.

## Control flow
The function reads architecture and CPU id strings from `perf_env`. If the arch is `s390`, it installs `evlist__s390_sample_raw`. If the arch is `x86`, the CPU id starts with `AuthenticAMD`, and the evlist contains AMD IBS events, it installs `evlist__amd_sample_raw`. Otherwise it leaves the callback unset.

## Dependencies
It depends on perf environment helpers, evlist structure, session/header context, string helpers, and declarations in `sample-raw.h`. The actual callback implementations live in architecture-specific files outside or adjacent to this set.

## Integration points
This function is called when initializing trace event raw sample interpretation for a perf.data file. It decouples generic perf event processing from platform-specific raw payload decoders.

## Risks
Detection depends on recorded `arch` and `cpuid` strings. Missing or nonstandard metadata prevents callback installation. Callback choice is coarse and assumes AMD IBS detection is sufficient for x86 vendor-specific raw decoding.

## Test/build signals
Signals include perf.data files with s390 metadata selecting the s390 callback, AMD IBS x86 files selecting the AMD callback, and other platforms leaving the callback null without errors.
