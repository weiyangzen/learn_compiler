# Research: sources/linux/tools/perf/util/perf_api_probe.h

## Purpose
`perf_api_probe.h` declares kernel perf API capability probes used by perf commands.

## Important APIs/data structures
The header declares boolean probes for AUX sample support, comm exec, CPU-wide recording, context-switch records, text-poke records, sample identifiers, build-id records, and cgroup records.

## Control flow
Callers invoke a probe before enabling the associated `perf_event_attr` field or feature. Each function returns true when the implementation believes the running kernel accepts the feature.

## Dependencies
It depends only on `<stdbool.h>` in the header; implementation dependencies are hidden in the C file.

## Integration points
Perf record/setup paths use this header to guard optional kernel features and provide compatibility with older kernels.

## Risks
Boolean results can conflate unsupported features with permission or environment failures. Callers should treat false as "do not enable automatically" rather than a precise kernel-version statement.

## Test/build signals
Build checks validate declarations. Runtime probes should be exercised on multiple kernel versions and permission configurations.
