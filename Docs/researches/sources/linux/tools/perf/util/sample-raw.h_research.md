# Research: sources/linux/tools/perf/util/sample-raw.h

## Purpose
`sample-raw.h` declares platform-specific raw sample dump hooks and the initializer that selects one for an evlist.

## Important APIs/data structures
The header forward-declares `struct evlist`, `union perf_event`, and `struct perf_sample`. It declares `evlist__s390_sample_raw`, `evlist__has_amd_ibs`, `evlist__amd_sample_raw`, and `evlist__init_trace_event_sample_raw`.

## Control flow
Generic setup calls the initializer, which assigns one of the declared callbacks into the evlist. Later raw sample dump paths invoke the selected callback with the evlist, event, and parsed sample.

## Dependencies
The header depends on perf environment type `struct perf_env` in the initializer declaration, but only forward declarations for the other core types are present.

## Integration points
It connects generic trace-event raw dumping to s390 and AMD IBS-specific decoders.

## Risks
The include guard comment names a different header, which is cosmetic but potentially confusing. The `perf_env` type is not forward-declared in this header, so includers must already have it visible or include a defining header before use in strict build modes.

## Test/build signals
Build coverage should include users that include this header directly. Runtime signals are correct callback installation and no callback for unsupported platforms.
