# Research: sources/linux/tools/perf/arch/x86/util/evsel.h

## Purpose

`evsel.h` is the local x86 perf event-selection header. It exposes the x86 helper that tells other x86 utility code whether a specific `evsel` is on a PMU with perf metrics support.

## Important APIs and Data Structures

The only declaration is:

```c
bool evsel__sys_has_perf_metrics(const struct evsel *evsel);
```

The header forward-relies on callers already seeing `struct evsel` and `bool` definitions through surrounding includes. It has a conventional include guard `_EVSEL_H`.

## Control Flow

There is no runtime control flow in this header. It makes the implementation in `evsel.c` available to other source files, notably `evlist.c`.

## Dependencies

The header depends on the compilation unit including it to have a visible declaration of `struct evsel` and `bool`. This file itself does not include generic headers, keeping it small but making include order important.

## Integration Points

`evlist.c` includes this header to use `evsel__sys_has_perf_metrics()` as part of topdown event grouping and ordering logic. It is the narrow bridge between per-event PMU capability detection and event-list-level policy.

## Risks

Because the header is minimal, adding new declarations may require adding explicit includes for `stdbool.h` or perf's `evsel` type to avoid include-order fragility. The generic-looking function name is arch-local here, so moving or reusing it outside the x86 utility context could cause naming confusion.

## Test/Build Signals

Build success of `evlist.c` and other x86 utility files is the main signal. Link success confirms the implementation in `evsel.c` is present. Runtime behavior is covered indirectly by topdown event ordering and classification tests.
